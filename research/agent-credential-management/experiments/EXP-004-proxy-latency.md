# EXP-004: Proxy Latency Benchmark

**Status:** Planned  
**Goal:** Quantify the latency overhead each proxy adds to a typical agent API call

---

## Motivation

Agent loops (plan → act → observe → plan) can make dozens of API calls per task. If each proxy adds 50ms, a 20-step agent loop adds 1 second of pure proxy overhead. This needs to be measured before committing to an architecture.

## Methodology

Baseline: direct call to `https://httpbin.org/get` (a simple HTTP echo endpoint)  
Measured: p50, p95, p99 latency with N=1000 requests for each proxy

```bash
# Baseline
for i in $(seq 1 1000); do
  curl -w "%{time_total}\n" -o /dev/null -s https://httpbin.org/get
done | awk '{sum+=$1; n++} END {print "mean:", sum/n}'

# With each proxy:
for i in $(seq 1 1000); do
  curl -x http://proxy:port \
       -w "%{time_total}\n" -o /dev/null -s https://httpbin.org/get
done
```

## What to Measure

| Metric | What it reveals |
|---|---|
| TLS handshake time | MITM CA cert generation overhead |
| TTFB (time to first byte) | Proxy processing overhead |
| Total request time | End-to-end overhead |
| CPU usage on proxy | Scalability ceiling |
| Memory usage (steady state) | Memory footprint per proxy instance |

## Expected Results

Based on architecture:
- **iron-proxy**: lowest overhead (Go, minimal processing pipeline)
- **onecli**: moderate (Rust gateway + PostgreSQL lookup per request is the concern)
- **agent-creds**: higher (gRPC vault call + Envoy overhead)
- **botlockbox**: moderate (memguard decrypt per request adds some overhead)

## Scalability Dimension

Also measure: what happens at 100 concurrent agent requests? Does the proxy become a bottleneck? This is critical for platforms with many concurrent agent invocations.
