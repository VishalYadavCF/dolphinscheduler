# Random Concepts

## RF_103 — Generic Thread-Safe DAG in Apache DolphinScheduler

**Concept: Generic DAG with ReentrantReadWriteLock**

DolphinScheduler's `DAG<Node, NodeInfo, EdgeInfo>` class uses Java Generics for full type-safety and a `ReentrantReadWriteLock` for concurrency — allowing multiple threads to read simultaneously while exclusive write locks protect structural mutations, enabling safe parallel workflow analysis across distributed master nodes.

> 📁 Source: `dolphinscheduler-common/src/main/java/org/apache/dolphinscheduler/common/graph/DAG.java`
