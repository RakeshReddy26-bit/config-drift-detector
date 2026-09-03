# Config Drift Detector

**Automated prevention of code-to-config drift in CI/CD pipelines.**

A developer adds `os.environ['STRIPE_SECRET']` to the code and forgets to add
`STRIPE_SECRET` to the Kubernetes manifest. Tests pass. Review passes. The
service crashes on deploy, in production, at the first request that touches that
line.

This tool catches it in the pull request.

`Python` · `AST` · `Eclipse JDT` · `Tree-sitter` · `GitHub Actions` · `Docker`

Built with [Murali Udutha](https://github.com/UduthaMurali) for Advanced
Software Engineering (Release Engineering), FH Kiel.

---

## Why existing tools miss this

| Tool | Reads code | Reads config | Compares the two |
|---|---|---|---|
| SonarQube | yes | no | **no** |
| KubeLinter | no | yes | **no** |
| dotenv-linter | no | yes (format only) | **no** |
| Snyk / Trivy | dependencies only | no | **no** |
| **Config Drift Detector** | **yes** | **yes** | **yes** |

Every tool in that list is excellent inside its own artifact. None of them opens
two different kinds of file and diffs them against each other. That gap is where
this class of bug lives, and it is the gap this tool fills — **cross-artifact
static analysis**.

Grounded in Rahman et al. (ICSE 2019) and Zhang et al. (FSE 2018, ICSE 2021).

---

## How it works

```
source code ──[ language scanner ]──┐
                                     ├──> set difference ──> DriftReport ──> exit code
deployment config ──[ parser ]──────┘
```

1. **Scan source** for every environment variable the code reads, using a real
   parser rather than a regex where one is available.
2. **Parse config** for every variable declared.
3. **Diff the two sets.**
4. **Classify severity** and exit non-zero on critical drift.

### Language scanners

| Language | Method | Fallback |
|---|---|---|
| Python | `ast` module — proper AST walk | — |
| Java | Eclipse JDT | regex scanner, no Maven build needed |
| C++ | Tree-sitter | regex scanner |

The fallbacks matter operationally: CI should not fail because a JDT build is
unavailable on a runner.

### Config parsers

Kubernetes YAML · Docker Compose · Dockerfile · `.env`

### Severity

| Level | Condition | PR gate |
|---|---|---|
| `critical` | Variable has **no fallback default** in code — the service will crash | **blocks** |
| `warning` | `os.getenv('X', 'default')` — degraded, not dead | reports |

This distinction is what makes the gate usable. A check that blocks on every
finding gets disabled within a week.

`.driftignore` suppresses known false positives such as `PATH` and `JAVA_HOME`.

---

## Use it in CI

```yaml
- uses: actions/checkout@v4
- uses: RakeshReddy26-bit/config-drift-detector@main
  with:
    source-paths: src/
    config-paths: k8s/deployment.yaml
    languages: python,java
    fail-on-drift: true
```

Or run it directly:

```bash
pip install -r requirements.txt
python main.py --source ./src --config ./k8s/deployment.yaml \
               --languages python --fail-on-drift
```

The action exposes `drift-detected`, `missing-count` and `report-json` as outputs, so a
later step can annotate the PR or post to Slack. `--json` gives the same report
on the CLI.

---

## Example

```
Scanning code: sample_app.py
  [FOUND IN CODE] os.getenv('DATABASE_URL')
  [FOUND IN CODE] os.getenv('API_KEY')
  [FOUND IN CODE] os.environ.get('REDIS_HOST')
  [FOUND IN CODE] os.environ['STRIPE_SECRET']

Scanning config: .env.example
  [DECLARED IN CONFIG] DATABASE_URL
  [DECLARED IN CONFIG] API_KEY
  [DECLARED IN CONFIG] REDIS_HOST

DRIFT DETECTED — 1 variable(s) missing from config
    MISSING --> STRIPE_SECRET   [critical: no default in code]
This Pull Request would be BLOCKED.
```

---

## Layout

```
main.py                  CLI entrypoint
scanners/python/         AST scanner
scanners/java/           Eclipse JDT scanner + regex fallback + pom.xml
scanners/cpp/            Tree-sitter scanner + regex fallback
parsers/                 kubernetes, docker_compose, dockerfile, env_file
engine/drift_engine.py   set comparison + DriftReport
action/                  GitHub Action definition and Dockerfile
tests/                   23 unit tests + fixtures
```

## Extending it

Adding a language means writing one scanner that emits a set of variable names.
The comparison engine, severity logic, parsers and the Action do not change.
Go support is a Go AST scanner and nothing else.
