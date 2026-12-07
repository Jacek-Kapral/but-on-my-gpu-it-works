# but-on-my-gpu-it-works
Production-style LLM inference platform: local GPU on k3s, remote failover, full observability and SLOs.

The classic excuse, turned into an engineering problem: what happens when my GPU is the thing that's down?

## Status and roadmap

- [:construction:] **Phase 0:** repo scaffolding and ROCm setup on the host 
- [:hourglass_flowing_sand:] **Phase 1:** vLLM serving a model on the local GPU
- [:hourglass_flowing_sand:] **Phase 2:** k3s cluster with GPU access
- [:hourglass_flowing_sand:] **Phase 3:** observability stack (Prometheus, Grafana, Loki, Tempo)
- [:hourglass_flowing_sand:] **Phase 4:** remote node, tunnel and gateway with failover
- [:hourglass_flowing_sand:] **Phase 5:** CI/CD and GitOps
- [:hourglass_flowing_sand:] **Phase 6:** SLOs, alerts and the "pull the plug" experiment