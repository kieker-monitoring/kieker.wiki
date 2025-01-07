# Next
- What to do with the api repo: https://github.com/kieker-monitoring/api ?
- What to do about the pages like https://kieker-monitoring.net/download/ and (currently, updates after every release would be necessary)
- Archiving old (& still open) issues such as [KIEKER-1157](https://github.com/kieker-monitoring/kieker/issues/2828)
  - GitHub Issues provides ``Close as not planned''.
- Incorporating new features (OpenTelemetry etc.)

# 2025-01-07
- LTB paper
  * Quickstart of pinpoint is not working out of the box, debugging is hopefully finished soon: https://github.com/pinpoint-apm/pinpoint/issues/11880
  * Marcel got started on Scouter: https://github.com/kieker-monitoring/moobench/pull/19
  * Finished technology: ElasticAPM
  * Fully open technologies: EaseAgent, Myperf4j, Dynatrace OneAgent, Skywalking
- MooBench issue: Benchmarking in forks is not possible, since the fork does not have the right to push to gh-pages: https://github.com/kieker-monitoring/moobench/issues/20
  * Solution for now: Kieker orga members can just use the main repo
  * Long-term: we need to configure benchmark execution in a way so its only done in the main repo (and forks can still run the execution checks)
- Kieker tool paper
  * docker compose works, gist translation into gradle is ongoing
  * Alternative: use one big docker compose instead of starting stuff via gradle
- [PR-2867](https://github.com/kieker-monitoring/kieker/pull/2867): Adapting to the new Coverage plugin. We don't see the build folder files, making debugging hard.
- Next meeting: 21st of January
