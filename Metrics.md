# Metrics

Module: `metrics/`

Micrometer/Prometheus metrics integration.

## Scope
- 指标采集抽象（`MetricCollector`）
- Prometheus exporter（HTTP endpoint）与 Prometheus collector 实现

## Key Classes
- `MetricCollector`
- `prometheus.PrometheusMetricCollector`
- `prometheus.PrometheusExporter`

## Minimal Sample (Prometheus)
```java
import io.github.cuihairu.redis.streaming.metrics.prometheus.PrometheusExporter;
import io.github.cuihairu.redis.streaming.metrics.prometheus.PrometheusMetricCollector;

PrometheusMetricCollector collector = new PrometheusMetricCollector("streaming");
try (PrometheusExporter exporter = new PrometheusExporter(9090)) {
    collector.incrementCounter("mq_messages_total");
    collector.setGauge("active_consumers", 3);
    // scrape: http://localhost:9090/metrics
}
```

## References
- Spring-Boot-Starter.md
- Spring-Boot-Starter-en.md
