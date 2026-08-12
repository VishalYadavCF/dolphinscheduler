# Apache DolphinScheduler

[![License](https://img.shields.io/badge/license-Apache%202-4EB1BA.svg)](https://www.apache.org/licenses/LICENSE-2.0.html)
![codecov](https://codecov.io/gh/apache/dolphinscheduler/branch/dev/graph/badge.svg)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=apache-dolphinscheduler&metric=alert_status)](https://sonarcloud.io/dashboard?id=apache-dolphinscheduler)
[![CN doc](https://img.shields.io/badge/文档-中文版-blue.svg)](README_zh_CN.md)

## What is DolphinScheduler?

DolphinScheduler is a **visual workflow automation platform** — think of it as a drag-and-drop tool for scheduling and running data pipelines. You define the steps, the dependencies between them, and when they should run. DolphinScheduler handles the rest: execution, retries, monitoring, and alerts.

It's designed for teams that need to coordinate complex, multi-step data jobs across different tools and systems — without writing a custom orchestration layer from scratch.

---

## Key Features

### 🖱️ Visual Workflow Builder
Create workflows by dragging and dropping tasks onto a canvas. Connect them to express dependencies. No code required for most use cases.

![workflow-definition](images/workflow-definition.png)

### 🔌 30+ Built-in Task Types
Run jobs across a wide range of systems out of the box:
- **Data processing:** Spark, Flink, Hive, DataX, SeaTunnel, Sqoop
- **Cloud services:** AWS EMR, SageMaker, Azure Data Factory, Aliyun Serverless Spark
- **Scripting:** Shell, Python, Java, SQL
- **ML & notebooks:** MLflow, Jupyter, Kubeflow, OpenMLDB
- **Other:** HTTP calls, gRPC, Kubernetes jobs, remote shell

### 🗄️ Wide Database Support
Connect to 25+ data sources including MySQL, PostgreSQL, Hive, Spark, Trino, Snowflake, ClickHouse, Doris, StarRocks, Oracle, SQL Server, and more.

### 📅 Flexible Scheduling
Set cron-based schedules, run on-demand, or trigger workflows via API. Backfill historical date ranges directly from the UI.

### 📊 Centralized Monitoring
Track every workflow and task in real time. View server health, resource usage, and job status from a single dashboard — no server access needed.

![monitor](images/monitor.png)

### 🔁 Workflow Versioning
Every change to a workflow is versioned. Roll back to a previous version or audit exactly what ran and when.

### ⏸️ Full Lifecycle Control
Pause, stop, or resume any running workflow or individual task at any time.

### 👥 Multi-Tenant & Permission Control
Assign workflows and data sources to projects with role-based access control. Supports multiple teams sharing one platform.

---

## Getting Started

### Quickest way: Docker (recommended for first-time users)

```bash
docker run --name dolphinscheduler-standalone \
  -p 12345:12345 \
  -d apache/dolphinscheduler-standalone-server:latest
```

Then open **http://localhost:12345/dolphinscheduler** in your browser.
Default login: `admin` / `dolphinscheduler123`

➡️ [Full Docker guide](https://dolphinscheduler.apache.org/en-us/docs/3.3.0-alpha/guide/start/docker)

### Other deployment options

| Option | Best for |
|--------|----------|
| [Standalone](https://dolphinscheduler.apache.org/en-us/docs/3.3.0-alpha/guide/installation/standalone) | Local testing & evaluation |
| [Docker](https://dolphinscheduler.apache.org/en-us/docs/3.3.0-alpha/guide/start/docker) | Quick trials, small teams |
| [Kubernetes](https://dolphinscheduler.apache.org/en-us/docs/3.3.0-alpha/guide/installation/kubernetes) | Production, auto-scaling |
| [Terraform](deploy/terraform/README.md) | Cloud-provisioned production |

---

## Screenshots

**Homepage** — Live summary of workflow and task status across your projects.

![home](images/home.png)

**Tree View** — Visualize task dependencies in a clear, hierarchical layout.

![workflow-tree](images/workflow-tree.png)

**Data Sources** — Manage connections to all your databases and external services in one place.

![data-source](images/data-source.png)

---

## Need Help?

- 🐛 [Report a bug or suggest a feature](https://github.com/apache/dolphinscheduler/issues/new/choose)
- 💬 [GitHub Discussions & Issues](https://github.com/apache/dolphinscheduler/issues)
- 📧 Mailing list: [users@dolphinscheduler.apache.org](mailto:users-subscribe@dolphinscheduler.apache.org)
- 🐦 [Twitter @dolphinschedule](https://twitter.com/dolphinschedule)

---

## Contributing

We welcome contributions of all kinds. See [How to contribute](docs/docs/en/contribute/join/contribute.md) to get started, or browse [good first issues](https://github.com/apache/dolphinscheduler/contribute).

---

<p align="center">
<br/>
<img src="./images/cncf-landscape-white-bg.jpg" width="175" alt="cncf-landscape"/>&nbsp;&nbsp;<img src="./images/cncf-white-bg.jpg" width="200" alt="cncf-logo"/>
<br/><br/>
DolphinScheduler is part of the <a href="https://landscape.cncf.io/?item=orchestration-management--scheduling-orchestration--dolphinscheduler">CNCF Cloud Native Landscape</a>.
</p>
