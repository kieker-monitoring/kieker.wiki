# 2026-12-18
- Ongoing pull request with Skywalking (check with David)
- For those moobench framework dependencies without risc-v docker, consider non-docker-based approaches
- dealing with loggingtimestamp: properly redesign it?
- Python method signature is different from Java
  - Have a look at the dar tool and use it in trace analysis
- Design discussion of incorporating Py4J-based Python-Java interface in AbstractService-AbstractLegacyTool hierarchy

# 2026-12-01
- MooBench archive on Zenodo (mha, dgr)
  - Using Zenodo as Apache replacement
- MooBench CI/CD on Jenkins (sya)
  - https://github.com/kieker-monitoring/moobench/issues/86
- MooBench on RISC-V (sya)
  - Most docker images do not provide `/risc64` images
- Trace Analysis Error (nka, sya, dgr)
  - [GH-54](https://github.com/kieker-monitoring/kieker/issues/3165)
- Python instrumentation (nka, sya)
  - Guest lecture/hackathon/assignment (sya)
  - Daphne's replication package has issues when trying to run the Python example application.
- Energy Measurement
  - Kieker
    - IPMI (Tenantos) vs. RAPL
    - TeaStore
    - JoularCore vs. Kieker
  - MooBench
    - Different languages
- Some conferences..
  - EASE2027
- Gradle update complete :)
- Uni-Hamburg VPN issue fixed :)
- Next meeting on Friday 18.12. 15:00 h

# 2026-11-20
- New people: nka, mha
- New time slot required
- OpenTelemetry Update (mha, rju)
  - [GH-52](https://github.com/kieker-monitoring/kieker/pull/3163)
  - Another PR from rju is also in preparation
- Kieker 2.0.4
  - 2.0.4 back to main (sya, dgr)
  - binary size (rju)
    - [GH-47](https://github.com/kieker-monitoring/kieker/pull/3156)
    - Let's also remove all occurrences of the PlantUML dependency where it's not used
- Python instrumentation (nka, sya)
  - 14.12. 14:15 -- 15:45 Guest Lecture (infSEPVS-01a)
  - 16.12. 12:15 -- 13:45 Kieker Hackathon (Übung zu infSEPVS-01a)
  - Talk abstract submitted to deRSE'26
  - Using IRL for Python record generation (rju, nka, sya)
- [Gradle Update](https://github.com/kieker-monitoring/kieker/pull/3110)
  - Maybe a fix: https://stackoverflow.com/questions/56293162/build-gradle-is-not-part-of-the-build-defined-by-settings-file
- Connecting to the Jenkins server from Uni-Hamburg VPN (mha, sya)
  - Checking on Monday Nov 23
- Trace backend: clickhouse

# 2026-10-23
- Agenda for the in-person Kieker Devs Meeting (Würzburg, Nov 9, 2026 10AM)
- mka
  - irl release is old (Kieker 1.10)
  - Eclipse 22 has the correct dependency (xtend version)
  - Change version string from the UI (Setting menu) doesn't update the value
  - Bachelor Thesis
    - Using MooBench for energy consumption benchmarking
    - Frameworks to try: Kieker-java and OpenTelemetry-java
- sya
  - Proceed with Kieker minor release before SSP

# 2026-10-05
- Agenda for in-person Kieker Devs Meeting (Nov 9 or Nov 12)
  - non-deterministic errors from Kieker CI build
  - ..
- sya: PR GH-31
- rju: how to fix irl issues
  - Probably we missed selecting features (on the
  - Kieker Project -> Eclipse -> Preferences -> Target Output configuration: select different attributes
  - change author, version
- dre: opendesk as a complex Enterprise Java software (rju)
  - Documentation https://docs.opendesk.eu/operations/getting-started/
  - Repo https://gitlab.opencode.de/bmi/opendesk/deployment/opendesk
# 2026-09-15
- yjo: unit-test implementation is almost done. JUnit version issues remain.
  - look at [`hamcrest`](https://github.com/hamcrest)
  - Rule for parameterize (there were issues running two runners)
- sya: I'm seeing more frequent Jenkins build errors
- dre: significant differences between non-instrumentation of Kieker-python and OpenTelemetry-python

# 2026-08-24
- Mohamed Khaled - Working on Energy Consumption Sampler
  - IRL related questions
  - Create an issue
- yjo: Overview the current implementation status of unit tests for the new PlnatUML pipeline (GH-28)
  - unit-testing a merge of multiple pdf files
  - 
- yjo: Two modes in py4j-kieker
  - client mode: works exactly the same as java tools apps
  - server mode
- Jenkins build errors caused by nondeterminism?

# 2026-08-10
- mha) Upgrading Kieker gradle to 8.14.5
  Adapting JPMS to Kieker: bug occurs and we may try reporting to the PlantUML Issues board
  See: https://plantuml.com/en/stdlib and https://github.com/plantuml/plantuml/issues/1446
  Also, there might be complication with Apache Batik, Apache FOP
- yjo) Test plantuml-mit-light

# 2026-07-27
- Unit test (GH-28): planned to be delivered until next Kieker meeting
  - Changes in the syntax (`@startuml`, `@startdot`)
- Using Kieker in SH
  - Setting up monitoring/logging (OpenTelemetry data) next week another meeting
  - Grafana, Prometheus, ElasticSearch
  - Will do architecture modeling of entire applications in the data center
- SSP'26
  - SYA: Kieker-4-Python: compile vs. non-compile
  - Marcel: Comparison of non- and moduled Kieker
    - See asynchronous (TCP) writer
    - measuring Kieker w/ Kieker could be a hassle
    - could use [async_profiler](https://github.com/async-profiler/async-profiler) instead
- SYA will do a trial run of MooBench tool paper for RSECon'26
# 2026-07-13
- Unit test
  - GH-28: DiagramDescription, getImageData, get warnings, errors, root cause.
- Using Kieker in SH
- Examples (Graphoppper, TeaStore) for JoularJX Sampler
- SSP'26
  - SYA: Time Measurement Pattern, Kieker-for-Python
  - DGR: Kieker4APR, recurse of self-improvement, (RJ: dataflow from SAR tool)
  - Marcel: Comparison of non- and moduled Kieker, non-determinism in TeeTime (debugging now)

# 2026-06-26
- PR fix: PlantUML pipeline for Trace-Analysis
- Possible thesis for next semester
- src-gen in the [`src-gen/kieker/model`](https://github.com/kieker-monitoring/kieker/tree/main/model/src-gen/kieker/model) directory
- Reworking src-gen in analysis
  - http://graphml.graphdrawing.org/specification.html
  - https://stackoverflow.com/questions/71242720/how-to-run-jaxb-xjc-task-with-gradle
- non-determinism on the new TeeTime-based TraceAnalysis. See GH-38

# 2026-06-15
- MooBench tool paper for [RSECon26](https://rsecon26.society-rse.org/)
- SSP26 manuscripts
  - Kieker-python fix
  - Marcel's ReNew Tool paper
  - Yorrick's extension paper
- Pull requests
  - PlantUML pipeline for Trace-Analysis
- opencode.de mirroring
  - Gained maintainership for the OpenCode project on https://gitlab.opencode.de/sh/fdm-sh/kieker-monitoring
  - later I will request to move the project as https://gitlab.opencode.de/sh/Kiel_University/kieker-monitoring
# 2026-05-26
- Possible topics for the research project student (CAU)
  - Extending TeaStore (use K6, add more business scenario)
  - Monitoring the open-source [metafresh](https://github.com/metasfresh/metasfresh) ERP system
- Kieker-APR
  - vLLM, llama 3
# 2026-05-11
- C++/native application monitoring: use netcat as a TCP endpoint
- TBD
- Getting real-time metrics from Kieker traces
  - https://opentelemetry.io/docs/collector
  - [otel exporter] -> [otel collector] <- [Prometheus]
  - Otel collector has [Prometheus receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.151.0/receiver/prometheusreceiver)
- More Kieker Monitoring Writers (in the future)
  - FileBinaryWriter vs. TCPBinaryWriter (vs. OtelCollectorWriter): Kieker Traces
    - We currently have this approach: BinaryFile -> otel-transformer
- Internship student
  - Energy measurement using Kieker Sampler Interface (use JoularJX)
  - Initiate the Kieker Sampler documentation
- Kieker-Python debugging (Shinhyung, Reiner)

# 2026-04-27
- Kieker 2.0.3
  - See and review [Alternative approach to make dummy asc files](https://github.com/kieker-monitoring/kieker/pull/3089)
- SSP publications
  - time measurement pattern: David
  - Kieker-python/otel-python: Shinhyung (1 or 2 papers, or separate it with David)
  - JPMS-based remodularization of Kieker: Marcel
# 2026-04-13
- Trace Analysis (Yorrick)
- Kieker 2.0.3 (Shinhyung)
- [GH-13-GetOERFromProto](https://github.com/kieker-monitoring/kieker/pull/2965): style check
- SPEC Repository fasttrack response (?)

# 2026-03-23
- Trace Analysis development help (Yorrick, Reiner)
- opencode.de via FDM.SH
  - `/FDM.SH/Kiel_University/...`
  - `/FDM.SH/Kiel_University/kieker-monitoring/kieker`
- Collective ownership
  - Kieker project. No refactoring necessary.
- Dependabot
  - (o) gradle.properties.. VERSION string variables
  - (x) build.gradle .. magic numbers
- Kieker 2.0.3 fix ..
- Kieker-4-python fix
- MooBench paper (RSECon'26/JOSS)
- kieker-source-instrumentation
  - kieker-source-instrumentation-dagere

# 2026-03-09
- Use temurin21 ([PR-3059](https://github.com/kieker-monitoring/kieker/pull/3059) requires Java21 binary)
- Kieker 2.0.3 release process (Shinhyung)
- opencode.de via FDM.SH
  - `/FDM.SH/Kiel_University/...`
- Scalability of otel-transformer (Write an issue)

# 2026-02-23
- MooBench
  - CI/CD result page on kieker-monitoring.net (Shinhyung)
  - Pull request (server url change)
- Kieker 2.0.3 release process: signing, OSSRH (Shinhyung)
- Kieker-4-Python
  - Instrument c function calls to Python code (Reiner)
- Monitoring Big applications with Kieker
  - Instrument part of the application and see the result
- Retrieving metrics (DAR, MVIS)

# 2026-01-26
- Energy measurement with MooBench (Shinhyung)
- MooBench CI/CD result page on kieker-monitoring.net (Shinhyung)
- Kieker 2.0.3 release process: signing, OSSRH (Shinhyung)
- Kieker modulization (Marcel)

# 2026-01-12
- Debugging the new Trace Analysis on `bin/dev/release-check-extended.sh` (Yorrick)
- Opentelemetry-js: current status (Shinhyung)
