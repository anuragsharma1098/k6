# k6 Enterprise Performance Testing Framework

A scalable, reusable, and enterprise-grade performance testing suite built with k6. This framework provides a structured approach to load testing, stress testing, and smoke testing with modular components for easy maintenance and extension.

## Features

- **Modular Architecture**: Reusable libraries, scenarios, and test configurations
- **Multiple Test Types**: Smoke, load, and stress testing scenarios
- **Configurable Endpoints**: Easy base URL and endpoint management
- **Custom Metrics**: Built-in response time, error rate, and request rate tracking
- **Data-Driven Testing**: CSV-based user data and configuration files
- **Thresholds and Assertions**: Pre-defined performance thresholds and checks
- **CI/CD Ready**: Designed for integration with continuous integration pipelines

## Project Structure

```
k6/
├── .github/
│   └── workflows/
│       └── performance-tests.yml  # GitHub Actions CI pipeline
├── README.md                 # Project documentation
├── data/
│   ├── config.json          # API endpoints and base configuration
│   └── users.csv            # Test user data for data-driven tests
├── lib/
│   ├── utils.js             # Utility functions (config loading, CSV parsing, URL building)
│   └── metrics.js           # Custom metrics and response recording
├── scenarios/
│   └── http_scenarios.js     # Test scenario definitions (smoke, load, stress)
├── tests/
│   ├── test1.js             # Main test file with all scenario functions
│   ├── smoke/
│   │   └── smoke_test.js    # Smoke test wrapper
│   ├── load/
│   │   └── load_test.js     # Load test wrapper
│   └── stress/
│       └── stress_test.js   # Stress test wrapper
└── results/                 # Output directory for test artifacts
```

## Prerequisites

- [k6](https://k6.io/docs/get-started/installation/) installed (version 0.40.0 or later)
- Node.js (optional, for advanced scripting or CI integration)

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/anuragsharma1098/k6.git
   cd k6
   ```
2. Install k6 if not already installed:

   ```bash
   # On macOS with Homebrew
   brew install k6

   # On Windows with Chocolatey
   choco install k6

   # Or download from https://k6.io/docs/get-started/installation/
   ```

## Containerized Usage

### Dev Container

Open this repository in VS Code and choose "Reopen in Container". The devcontainer is defined in `.devcontainer/devcontainer.json` and uses the official `grafana/k6` binary for local development.

### Docker Compose

For a new clone, create the local environment file before using Compose:

```bash
cp .env.example .env
```

Fill in the Grafana Cloud values in `.env` before streaming metrics. Do not overwrite an existing `.env`.

Use the included `docker-compose.yml` to run k6 tests without installing k6 locally:

```bash
docker compose up --build --detach
```

Then run test commands with:

```bash
docker compose run --rm k6 run tests/smoke/smoke_test.js
```

To stop and remove the container:

```bash
docker compose down
```

## Configuration

### Base URL Configuration

The base URL is configured in `data/config.json`:

```json
{
  "baseUrl": "https://quickpizza.grafana.com",
  "endpoints": {
    "login": "/auth/login",
    "todos": "/api/quotes",
    "ping": "/"
  },
  "defaultToken": "",
  "logLevel": "info"
}
```

To change the base URL for testing different environments:

1. Edit `data/config.json` and update the `baseUrl` field
2. Or use environment variables (if env support is added):
   ```bash
   k6 run --env BASE_URL=https://staging-api.example.com tests/test1.js
   ```

### Test Data

User data for data-driven tests is stored in `data/users.csv`:

```csv
username,password,email
admin,admin123,admin@example.com
user1,user1password,user1@example.com
user2,user2password,user2@example.com
```

## Running Tests

### Smoke Test

Quick validation test to ensure basic functionality:

```bash
k6 run tests/smoke/smoke_test.js
```

### Load Test

Gradual load increase to test performance under normal conditions:

```bash
k6 run tests/load/load_test.js
```

### Stress Test

High-load test to find breaking points:

```bash
k6 run tests/stress/stress_test.js
```

### Full Scenario Suite

Run all scenarios defined in the configuration:

```bash
k6 run tests/test1.js
```

### Custom Options

Override default settings:

```bash
# Run with custom VUs and duration
k6 run --vus 10 --duration 30s tests/smoke/smoke_test.js

# Output results to file
k6 run --out json=results/test_results.json tests/test1.js

# Run with HTML report
k6 run --out json=results/test_results.json tests/test1.js
# Then use k6-reporter or similar for HTML generation
```

## Test Scenarios

### Smoke Scenario

- **Executor**: `constant-vus`
- **VUs**: 5
- **Duration**: 30 seconds
- **Purpose**: Basic functionality validation

### Load Scenario

- **Executor**: `ramping-vus`
- **Stages**: Ramp up to 50 VUs over 4 minutes, then ramp down
- **Purpose**: Performance testing under normal load

### Stress Scenario

- **Executor**: `per-vu-iterations`
- **VUs**: 50
- **Iterations**: 20 per VU
- **Max Duration**: 10 minutes
- **Purpose**: Breaking point identification

## Metrics and Monitoring

The framework includes custom metrics:

- **Response Time Trend**: Tracks response times (95th, 99th percentiles)
- **Request Rate**: Measures requests per second
- **Error Counter**: Counts failed requests

Thresholds are defined in scenarios:

- HTTP request duration: p(95) < 500ms, p(99) < 1000ms
- Error rate: < 1%

## Grafana Cloud Metrics

The `experimental-prometheus-rw` k6 output streams test metrics to Grafana Cloud Metrics while a test runs. It sends metrics, not log lines; this setup does not send `console.log()` output to Grafana Loki. The remote-write output is experimental, so use a current k6 version that supports it.

### Configure Grafana Cloud

1. In the Grafana Cloud Portal, open your stack and select **Details**.
2. In the **Metrics / Prometheus** section, copy the remote-write endpoint and instance ID. The endpoint ends in `/api/prom/push`; the instance ID is the username.
3. Create a Cloud Access Policy with the `metrics:write` scope and create a token for it. Use the token as the password.
4. Create `.env` from `.env.example` if you have not already, then set:
   - `K6_PROMETHEUS_RW_SERVER_URL` to the remote-write endpoint.
   - `K6_PROMETHEUS_RW_USERNAME` to the instance ID.
   - `K6_PROMETHEUS_RW_PASSWORD` to the access-policy token.

The `.env` file is ignored by Git. Never commit or share the token. See the [Grafana Cloud Prometheus documentation](https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/) and [k6 Prometheus remote-write documentation](https://grafana.com/docs/k6/latest/results-output/real-time/prometheus-remote-write/).

### Run tests with remote write

Docker Compose reads `.env` into the k6 container. Include the output option on **each** run that should stream metrics:

```bash
docker compose run --rm k6 run -o experimental-prometheus-rw tests/smoke/smoke_test.js
docker compose run --rm k6 run -o experimental-prometheus-rw tests/load/load_test.js
```

If running k6 directly in Bash, load `.env` into the current terminal and run the test:

```bash
while IFS='=' read -r name value; do
  export "$name=$value"
done < .env

k6 run -o experimental-prometheus-rw tests/smoke/smoke_test.js
```

Replace the test path with `tests/load/load_test.js` or another script as needed. The environment variables remain set only in that terminal session.

### Stream metrics from GitHub Actions

The performance-test workflow sends metrics to Grafana for pushes to `main` or `develop` and manual runs from those branches when its repository secrets are configured:

1. In GitHub, open **Settings → Secrets and variables → Actions**.
2. Add these repository secrets using the same values as in `.env`:
   - `K6_PROMETHEUS_RW_SERVER_URL`
   - `K6_PROMETHEUS_RW_USERNAME`
   - `K6_PROMETHEUS_RW_PASSWORD`
3. Push a commit to `main` or `develop` to trigger the smoke test. The run will include the remote-write output and continue uploading its JSON result artifact.
4. To choose a test manually, open **Actions → Performance Tests → Run workflow**, select `main` or `develop`, choose `smoke`, `load`, or `stress`, and click **Run workflow**. The workflow must first be merged into the repository's default branch for the manual-run button to appear.

If all three secrets are unset, the workflow runs without Grafana output. If only some are set on a push or trusted-branch manual run, the test step fails with a configuration message. Pull-request runs do not receive the Grafana secrets and do not send metrics. Automatic runs execute the smoke test; manual runs can select smoke, load, or stress.

### View metrics in Grafana

1. Open **Explore** and select your Grafana Cloud **Prometheus** data source, not Logs/Loki.
2. Set the time range to **Last 15 minutes** and query:

   ```promql
   k6_http_reqs_total
   ```

   Other useful queries (replace `load` with `smoke` or `stress`; the `test_suite` label is set by the GitHub Actions workflow):

   | What | PromQL |
   | --- | --- |
   | Requests per second | `sum(rate(k6_http_reqs_total{test_suite="load"}[1m]))` |
   | Average latency (seconds) | `k6_http_req_duration_avg{test_suite="load"}` |
   | p95 / p99 latency (seconds) | `k6_http_req_duration_p95{test_suite="load"}`, `k6_http_req_duration_p99{test_suite="load"}` |
   | Time to first byte, p95 (seconds) | `k6_http_req_waiting_p95{test_suite="load"}` |
   | Failed request rate (0 to 1) | `k6_http_req_failed_rate{test_suite="load"}` |
   | Check pass rate (0 to 1) | `k6_checks_rate{test_suite="load"}` |
   | Active virtual users | `k6_vus{test_suite="load"}` |
   | Data received (bytes/second) | `sum(rate(k6_data_received_total{test_suite="load"}[1m]))` |

   Every latency metric is available as `_avg`, `_min`, `_med`, `_max`, `_p90`, `_p95`, `_p99`, `_count`, and `_sum`. In CI, the `testid` label (for example `load-42-1`) identifies a single run.

3. To add a dashboard, go to **Dashboards → New → Import**, enter dashboard ID [19665](https://grafana.com/grafana/dashboards/19665-k6-prometheus/), and select your Cloud Prometheus data source.
4. Use the dashboard refresh menu to select a 5-second or 10-second refresh interval while a test is running.

Some panels can show **No data** if the selected time range has no samples for the panel's query. Confirm ingestion in Explore first.

## Extending the Framework

### Adding New Tests

1. Create a new test file in `tests/`
2. Import required utilities from `lib/`
3. Define test logic using k6 APIs
4. Add to scenarios in `scenarios/http_scenarios.js` if needed

### Adding New Endpoints

1. Update `data/config.json` with new endpoint paths
2. Use `buildUrl()` utility in test code

### Custom Metrics

1. Define new metrics in `lib/metrics.js`
2. Record them in test functions

## CI/CD Integration

This project includes a GitHub Actions workflow (`.github/workflows/performance-tests.yml`) that automatically runs performance tests on every push and pull request to the `main` and `day_1` branches.

### What the CI Pipeline Does

- **Smoke Tests**: Validates basic functionality
- **Load Tests**: Tests performance under normal load conditions
- **Stress Tests**: Identifies breaking points under high load
- **Result Artifacts**: Uploads JSON results for analysis

### GitHub Actions Workflow

The workflow file (`.github/workflows/performance-tests.yml`) includes:

```yaml
name: Performance Tests
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
```

**Steps:**

1. Checkout code
2. Setup k6
3. Run the smoke test, or the suite selected for a manual run (smoke, load, or stress)
4. Upload JSON result artifacts
5. Comment on PRs with performance metrics

### Viewing Test Results

- **Artifacts**: Download JSON results from the Actions tab
- **PR Comments**: Automatic summaries posted to pull requests
- **Metrics**: Response times, error rates, and throughput statistics

### Azure Pipelines Example

For Azure DevOps pipelines:

```yaml
steps:
- task: k6-load-test@1
  inputs:
    filename: 'tests/test1.js'
    args: '--out json=results/test_results.json'
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-test-type`
3. Make your changes and add tests
4. Run tests: `k6 run tests/test1.js`
5. Commit your changes: `git commit -am 'Add new test type'`
6. Push to the branch: `git push origin feature/new-test-type`
7. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions or issues:

- Check the [k6 documentation](https://k6.io/docs/)
- Open an issue in this repository
- Join the [k6 community](https://community.k6.io/)
