# Ahmed Ali Hassan

CS at FAST-NUCES ’28 · [LinkedIn](https://www.linkedin.com/in/ahmed-ali-hassan911/) · [Email](mailto:ahmedali.xhassan@gmail.com)

I build backend systems in Python and C++. To see where they break, I replay traffic spikes and stop workers mid-job.

## [TinyServe](https://github.com/ahmedforge/tinyserve) · LLM scheduling

I built an inference simulator to study how short requests get stuck behind long ones. The scheduler runs in C++17, with a FastAPI gateway connected through pybind11.

In a 120-request simulation, two tenants shared eight batch slots. Switching from FIFO to round-robin scheduling cut the quieter tenant’s p95 time to first token from **9.58 s to 1.30 s**.

[![Time to first token for the quieter tenant’s 32 requests. FIFO climbs to 10 seconds while fair rotation stays at or below 1.5 seconds. Open the interactive replay.](assets/tenant-fairness.svg)](https://ahmedforge.github.io/tinyserve/)

**[Replay demo →](https://ahmedforge.github.io/tinyserve/)** · [Benchmarks](https://github.com/ahmedforge/tinyserve/blob/main/docs/benchmarks.md) · [C++ source](https://github.com/ahmedforge/tinyserve/blob/main/src/scheduler.cpp)

## More projects

**[DistribuQueue](https://github.com/ahmedforge/distributed-task-queue)** · A PDF rendering queue backed by PostgreSQL and Redis. When I stopped a worker mid-run, all four interrupted jobs recovered and produced valid ZIP files.

**[PDF Workspace](https://github.com/ahmedforge/pdf-backend)** · A React reader with pgvector search. [Ask a question about the sample PDF](https://white-grass-09deb0b00.1.azurestaticapps.net/) and follow a citation to the highlighted passage.

**[Adaptive Study Coach](https://github.com/ahmedforge/adaptive-study-coach)** · A math practice app for FAST-NUCES students that uses a 12-question diagnostic to pick topics for revision.

**[Rate Limiter Visualizer](https://github.com/ahmedforge/rate-limiter-visualizer)** · A terminal demo comparing token bucket, leaky bucket, and sliding window algorithms under identical traffic bursts.
