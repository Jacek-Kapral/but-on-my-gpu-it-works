# but-on-my-gpu-it-works
Production-style LLM inference platform: local GPU on k3s, remote failover, full observability and SLOs.

The classic excuse, turned into an engineering problem: what happens when my GPU is the thing that's down?

## Status and roadmap

- :white_check_mark: **Phase 0:** repo scaffolding and ROCm setup on the host 
- :white_check_mark: **Phase 1:** vLLM serving a model on the local GPU
- :construction: **Phase 2:** k3s cluster with GPU access
- :hourglass_flowing_sand: **Phase 3:** observability stack (Prometheus, Grafana, Loki, Tempo)
- :hourglass_flowing_sand: **Phase 4:** remote node, tunnel and gateway with failover
- :hourglass_flowing_sand: **Phase 5:** CI/CD and GitOps
- :hourglass_flowing_sand: **Phase 6:** SLOs, alerts and the "pull the plug" experiment

## Documentation

- [ADR 0001: host OS choice](docs/adr/0001-use-ubuntu-26-04-on-host.md)
- [ADR 0002: inference in containers](docs/adr/0002-run-inference-in-containers.md)
- [Host setup notes](docs/host-setup.md)
- [Phase 1 notes: vLLM results and KV cache budget](docs/phase-1-vllm.md)
