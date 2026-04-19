# Random Concepts — Apache DolphinScheduler

## RF-102 | SPI Plugin System

**Concept: Priority-Based SPI Plugin Loading**

DolphinScheduler uses a `PrioritySPI` interface to dynamically discover and load plugins (task types, data sources, registries) at runtime via Java's `ServiceLoader`. Plugins declare priority, so higher-priority implementations override defaults — enabling zero-code extensibility without touching core engine logic.
