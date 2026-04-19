# Random Concepts — Apache DolphinScheduler

## RF-101 | Concept: DAG-Based Workflow Execution

DolphinScheduler models workflows as **Directed Acyclic Graphs (DAGs)**, where each node is a task and edges represent execution dependencies. The `IWorkflowGraph` interface abstracts this graph, allowing the Master server to detect independent branches and execute them **in parallel**, maximising throughput while guaranteeing no circular dependencies ever form.
