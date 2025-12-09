# Next
- What to do with the api repo: https://github.com/kieker-monitoring/api ?
- What to do about the pages like https://kieker-monitoring.net/download/ and (currently, updates after every release would be necessary)
- Archiving old (& still open) issues such as [KIEKER-1157](https://github.com/kieker-monitoring/kieker/issues/2828)
  - GitHub Issues provides ``Close as not planned''.
- Incorporating new features (OpenTelemetry etc.)
- Redundancy issue when packaging Kieker

# 2025-12-09
- New framework for MooBench (ongoing by Shinhyung)
  - OpenTelemetry for javascript
  - Past work on Web application (Javascript) automatic instrumentation (Reiner & Shinhyung)
  - kieker-lang-pack-c: kernel visualization (ongoing by Shinhyung)
- Monitoring OpenExchange (Reiner)
  - Compilation issue
- kieker project mirror on opencode.de (Reiner)
- Next meeting on Jan 6, 2026
  - [New page: Kieker Dev Meetings 2026](https://github.com/kieker-monitoring/kieker/wiki/Kieker-Dev-Meetings-2026)

# 2025-11-25
- 2.0.3 release
- Fix unstable build (main branch)
- Trying Dynatrace agent
  - OpenTelemetry
  - Cassandra (instead of in-memory storage)
- Monitoring Open-Xchange AppSuite 8
  - https://gitlab.opencode.de/bmi/opendesk/component-code/groupware/appsuite8

# 2025-10-14
- Deploying junit-jupiter 6.0.0 requires Java 17 [GH-22](https://github.com/kieker-monitoring/kieker/issues/2992)
- kieker-release-check still uses openjdk11 docker image [GH-23](https://github.com/kieker-monitoring/kieker/issues/3000)
- Tracing paper
  - OpenTelemetry-java and Skywalking-java work on Raspberry Pi 4 (Shinhyung)
  - Use OneDrive for sharing experimental data (David)
  - Scouter: still throwing away traces (Marcel)
- Meeting next week on Tuesday, October 21

# 2025-09-30
- Tracing Paper
  - EasyAgent (shinhyung)
    - on hold (possibly, just implement our own method-level tracer)
  - Scouter (Marcel)
    - TBD
  - Produce another set of results on Raspberry Pi 4 (ARM64)?
# 2025-09-17
- Tracing Paper
  - EaseAgent (shinhyung)
    - uses the [ByteBuddy technology](https://github.com/megaease/easeagent?tab=readme-ov-file#description) and implements [Google's Dapper tracing](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/)
    - provides high-level APIs, some undocumented. Maybe I just need some configuration to run method-level tracing.
- Kieker
  - Dependency versions maintained by [`gradle.properties`](https://github.com/kieker-monitoring/kieker/blob/main/gradle.properties)
    - https://github.com/dependabot/dependabot-core/issues/1618
    - https://github.com/ben-manes/gradle-versions-plugin
  - Support for IntelliJ (particularly Kieker coding convention migration)
- MooBench agents
  - Skywalking
  - Scouter (TBD)

# 2025-09-02
- Migrate to OSSRH staging API (merged)
- Provide new paper to the README.md file (Shinhyung)
  - Yang, S., Reichelt, D. G., Jung, R., Hansson, M., & Hasselbring, W. (2025, May). The Kieker Observability Framework Version 2. In Companion of the 16th ACM/SPEC International Conference on Performance Engineering (pp. 11-15).
- Renew-Kieker: Paper, Binary writer (TCP writer: how to set it up) (Marcel)
- Tracing paper: maybe some draft by next meeting (David)

# 2025-08-06
- Kieker maven upload ([GH-17](https://github.com/kieker-monitoring/kieker/issues/2964))
  - shinhyung: wants to continue looking at it after SSP25 submission
- [OpenProject](https://www.openproject.org/community-edition/) instead of Confluence
  - now that they change license policy from October
- Observability of the Module-based [Renew](http://www.renew.de/) Framework (Marcel, Shinhyung)
  - Dynamic loading of module layers is hard to deal with. Most module-based framework may not use the feature.
  - [source code instrumentation](https://github.com/DaGeRe/kieker-source-instrumentation-dagere), works until it freezes (in a few moments..).
  - Try to use VisualVM for debugging
  - Try to modify module-info of the loader .. AspectJ might work (hopefully.)
- Note: Renew vs. [Layrry](https://github.com/moditect/layrry)

# 2025-07-22
- Kieker snapshot maven upload issue: [GH-17](https://github.com/kieker-monitoring/kieker/issues/2964)
  - First thing: check the Maven central API changes
  - https://central.sonatype.org/pages/ossrh-eol/
  - https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/#configuring-the-repository
- Review pull request: https://github.com/kieker-monitoring/kieker/pull/2965 (Shinhyung)
- Observability of the Module-based [Renew](http://www.renew.de/) Framework (Marcel, Shinhyung)
  - Try to use exported environment variables
  - Programatically load java agents in all plugins/modules
  - Use Kieker source instrumentation (https://github.com/DaGeRe/kieker-source-instrumentation-dagere)
  - Try to get results and publish to SSP
- SustainKieker meeting in Leipzig
  - Check hybrid meeting availability (David)

# 2025-07-01
- [coroot](https://github.com/coroot/coroot): observability framework using eBPF. ([OpenTelemetry for Go blog post](https://coroot.com/blog/opentelemetry-for-go-measuring-the-overhead/))
- Progress on GitHub runner performance changes (Shinhyung)
  - Provide statistical data (mean, stddev)
  - Kernel versions comparison
- Monitoring Renew with Kieker (Shinhyung, Marcel)
- Using TeeTime as an automatic module (Marcel)

# 2025-06-17
- Current progress and discussion for MooBench change point detection
- [GH-15] https://github.com/kieker-monitoring/kieker/issues/2944
- Retire old trace-analysis (shinhyung)

# 2025-06-03
- Updating sar and mop
  - Update `org.junit.Test` to `org.junit.jupiter.api.Test`
- upgrade Kieker to Java 17 (Marcel)
- Move to standard JDK docker image

# 2025-05-23
- Nyrkio examples (Shinhyung)
- Merge requests
  - Kafka 4.0.0 and jdk24 (Shinhyung)
  - gradle (Marcel)
- Submitting Kieker to Apache / CNCF
- SSP
  - Span to Records (David)
  - Nyrkio (Shinhyung)
  - Petri nets (Marcel)
- Next meeting: 03.06.2025 17:00 h

# 2025-04-30
- [GH-11] Java 23 compatibility with AspectJ -> update to 1.9.24
  - Make a minimal test case whether the new Kieker build works (Shinhyung)
- Update bytebuddy to the latest
- Tutorial contents
- Span to Records proof of concept implementation for SSP 2025

# 2025-04-15
- Kieker 4 Python probe still exhibits some issue.
  - No errors reported but **almost no execution time**. The overall benchmarking runtime decreased from 29 hrs to 15 hrs (See the build time trending graph [here](https://github.com/user-attachments/assets/2cf0a103-9e47-4c9e-b07a-9f71c96886f6)).
  - We can disable write-to-file approaches after fixing the current issue.
  - Start debugging "No loggging - A" (Reiner)
- More agents
  - [coroot](https://coroot.com/) ([GitHub repo](https://github.com/coroot/coroot)) (OpenTelemetry, eBPF)
  - [SigNoz](https://signoz.io/) ([GitHub repo](https://github.com/SigNoz/signoz)) (OpenTelemetry)
  - [Pixie](https://px.dev/) ([GitHub repo](https://github.com/pixie-io/pixie)) (eBPF)
  - Java Mission Control (JMC)
- Preliminary results of MooBench on Raspberry Pi 5 is available (benchmark time is too short: ~8 hrs)
- Petri net
  - General approaches to make an interdisciplinary research between Kieker and Petri net.
  - Need an example with concurrent operations, e.g., TeaStore
- OpenTelemetry/Prometheus - io.opentelemetry.exporter.logging.LoggingSpanExporter is executed
  - locally it works fine. Probably with CI configurations.
- Some issue with the Kieker release process. (David)
# 2025-04-01
- Adding [PlantUML](https://plantuml.com/) support in Trace Analysis
  * Make the graph generation par generic, so other analyisis (e.g., dar and sar) can use it
- Kieker for python repository fixed
- Gradle update to 8.13:
  * Build in Jenkins fails due to missing linux lib (ld-linux-x86-64.so.2)
  * Maybe a problem with the used docker image
- MyPerf4j:
  * Some scheduler threads are created -> possible cause for the system not terminating
- More agents:
  * [TAU](https://www.cs.uoregon.edu/research/tau/home.php), [GitHub repo](https://github.com/UO-OACISS/tau2)
  * [score-p](https://www.vi-hps.org/projects/score-p/), [GitLab repo](https://gitlab.com/score-p/scorep)
- Make a 2.0.3 release (David)
- Launch the new trace analysis after the 2.0.3 release

# 2025-03-18
- Pinpoint: Step by step debugging necessary, log files seem to "disappear"
- MooBench Kieker-python: Doesn't work anymore (https://github.com/kieker-monitoring/moobench/actions/runs/13917873477), can anybody have a look?
  * Further errors, needs debugging
- Easeagent (Shinhyung): Their Spring Petclinic Benchmark works (with minor changes. See this [branch](https://github.com/shinhyungyang/easeagent-spring-petclinic/tree/reconfigure-demo)). It uses the Grafana Tempo backend. Easeagent uses a plugin system to enable traceability for different services. Currently testing a mockup plugin, which will become a Moobench plugin.
- Marcel started MyPerf4j (added agent)
  * Currently not terminating
  * Probably next step: visualvm / jstack
- Potential venue: https://dsd-seaa.com/seaa-call-for-papers-2025/

# 2025-03-04
- Pinpoint, Skywalking, Scouter mostly done. Marcel can have a look at MyPerf4j.
- For downloading software, use archive.apache.org instead of {downloads,dlcdn}.apache.org
- Submit MooBench paper & also to SPEC RG repository
- Keep looking at PR-2868 (Update gradle wrapper to 8.12.1) (Marcel access to the Kiel SE Jenkins (including VPN access))
- Marcel's master student: GitHub action benchmark uses Kieker to instrument the target application and create call trees and find performance changes, using peass (Root Cause Analysis: https://github.com/DaGeRe/peass).

# 2025-02-19
- SustainKieker Hackathon demonstration (failed on a new laptop. looking into it)
- Fix logging backend for the Kieker agent
- Organize documentation for the Kieker tools ([[GH-6] Restructure Tool Documentation](https://github.com/kieker-monitoring/kieker/issues/2875))

# 2025-02-05
- Kieker tool paper: Finished, wait for reviews 
- Comparison paper (candidate venues: [SNPD2025](https://acisinternational.org/conferences/snpd-2025-summeri/), [QRS2025](https://qrs25.techconf.org/))
- Easeagent: Shinhyung works on it 
- Scouter: Go with 1. No Instrumentation, 2. Instrumentation and Profiling, and 3. Disabled Profiling
- Replicating MooBench performance anomaly ([see diagrams here](https://kieker-monitoring.github.io/moobench/dev/bench/)) from [cf3c08d](https://github.com/kieker-monitoring/moobench/actions/runs/12696793505/job/35391618006) to [59d51e3](https://github.com/kieker-monitoring/moobench/actions/runs/12709758294/job/35429417427) (SSP2025).
- Skywalking: Marcel is working on it.
- Kieker Hackathon @ deRSE25
- Raspberry Pi 4&5, RISC-V (planned)

# 2025-01-21
- MooBench: There was a failure for two weeks, hopefully fixed now: https://github.com/kieker-monitoring/moobench/pull/23
- Scouter is now supported by MooBench: https://github.com/kieker-monitoring/moobench/pull/22
- "Forking" records in TeeTime: Use `Distributor`
- Next steps
  * MooBench: Shinhyung adds new agents
  * MooBench: Marcel will integrate Skywalking, David will integrate Dynatrace OneAgent 
  * Kieker: Coverage plugin still fails for some reason (https://build.se.informatik.uni-kiel.de/view/Kieker/job/kieker-dev/view/change-requests/job/PR-2867/40), Shinhyung has a look at it
  * Improve performance of otel transformer: Switch log level to trace
- Benchmarking tracing tools paper: Try to aim for SERA (21.2.) https://acisinternational.org/conferences/sera-2025/ (at least the deadline)
- Next meeting: 5.2. 17:00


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
