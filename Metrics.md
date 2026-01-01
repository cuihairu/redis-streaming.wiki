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
- `starter.metrics.MqMicrometerCollector`（MQ 内部指标，Micrometer）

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

## MQ Metrics (Micrometer)

When using `spring-boot-starter`, you can install a Micrometer collector for MQ via `MqMetrics.setCollector(...)`.

Common metric names:
- `redis_streaming_mq_inflight` (gauge, tag: `consumer`)
- `redis_streaming_mq_max_inflight` (gauge, tag: `consumer`)
- `redis_streaming_mq_max_leased_partitions` (gauge, tag: `consumer`)
- `redis_streaming_mq_backpressure_wait_total` (counter, tag: `consumer`)
- `redis_streaming_mq_backpressure_wait_ms` (timer, tag: `consumer`)
- `redis_streaming_mq_eligible_partitions` (gauge, tags: `consumer`, `topic`, `group`)
- `redis_streaming_mq_leased_partitions` (gauge, tags: `consumer`, `topic`, `group`)

## References
- Spring-Boot-Starter.md
- Spring-Boot-Starter-en.md
