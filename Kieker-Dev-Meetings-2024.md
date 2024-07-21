# 2024-17-17
- Release check for main fails: https://build.se.informatik.uni-kiel.de/view/Kieker/job/kieker-release-check/job/main/186/consoleFull
	-> David has a look at it
- Issue import to GitHub
	* Shinhyung used https://github.com/gavinr/github-csv-tools -> didn't work by now, and doesn't import comments anyhow
	* Tool https://github.com/DaGeRe/github-issue-copyer/ might work (and produces issues like https://github.com/jenkinsci/peass-ci-plugin/issues/3) -> Shinhyung has a look a it
- Shinhyung resolved Kieker-Python issue
	* https://build.se.informatik.uni-kiel.de/view/Kieker/job/kieker-moobench/job/main/ started again, wait for results and check https://kieker-monitoring.net/performance-benchmarks/
- Cloudprofiler
	* Comparable MooBench state: https://github.com/kieker-monitoring/moobench/tree/disl
	* Example of instrumented call: https://github.com/kieker-monitoring/moobench/blob/disl/frameworks/Kieker-java-sourceinstrumentation/functions.sh

# 2024-07-03
- Switch to github for the ticket system
  * @rju has created a backup of the tickets and will send them to Shinhyung.
- Cloudprofiler: Shinhyung discusses running it with MooBench 
- What to do with the content of Confluence?
  * Passwords got to an encrypted keypass file and then onto a github private repository
  * Release documentation will be moved to the readthedocs documentation
  * Meetings minutes will be moved to GitHub wiki
- Release preparation 2.0.0

# 2024-06-05
- TeaStore
  * https://gist.github.com/DaGeRe/99474686ea7cc6848a79a5c433945141
- OpenTelemetry compability
  * Bachelor thesis (not reusable): Create a TeeTime stage that exports Kieker OperationExecutionRecords to OpenTelemetry span
  * Willi suggest: Use IRL for compatibility DSL / Xtext
- Python (Serafims work)
  * https://kieker-monitoring.atlassian.net/browse/KIEKER-1983 -> Shinhyung needs Jira and Jenkins access, and than takes care of it
- Release: https://kieker-monitoring.atlassian.net/browse/KIEKER-1809

# 2024-05-29
- MooBench: Since results are reasonably stable, no increase of `NUM_OF_LOOPS (https://github.com/kieker-monitoring/moobench/issues/9 )
- Logging doesn’t work in MooBench: https://github.com/kieker-monitoring/moobench/issues/12 
- Whats the matter with `PutStrategy` and `InsertBehaviour`? (Default value currently makes multiple thread monitoring hard)

# 2024-05-17
- PR Spring Extraction
- MooBench: JDK 11 to 21 update -> Examine changes in SSP paper
- MooBench Jenkins data: https://maui.se.informatik.uni-kiel.de/repo/moobench/ 
- MooBench Jenkins data analysis: https://github.com/kieker-monitoring/moobench/tree/main/tools/compile-results 
- MooBench kieker-python (https://build.se.informatik.uni-kiel.de/view/Kieker/job/kieker-moobench/job/main/ fails) => David creates ticket (Created: https://kieker-monitoring.atlassian.net/browse/KIEKER-1983 )
- Gradle update to 8.7 should happen

# 2024-04-24
- Spring boot: Still in progress (David)
- Security problem in documentation: Still in progess (https://kieker-monitoring.atlassian.net/browse/KIEKER-1982 Reiner)
- `build.gradle` publishing: Try to move to parent build.gradle (David)
- Spring probe extraction: Wait for build in https://build.se.informatik.uni-kiel.de/view/Kieker/job/kieker-dev/view/change-requests/job/PR-548/, whether implementation "net.kieker-monitoring:kieker:${kiekerVersion}:spring" works
- git command not found for main release check (https://build.se.informatik.uni-kiel.de/view/Kieker/job/kieker-release-check/job/main/75/console) -> David contacts Matthias
- Open tickets for 2.0.0
  * https://kieker-monitoring.atlassian.net/browse/KIEKER-1809  (wait for Matthias)
  * https://kieker-monitoring.atlassian.net/browse/KIEKER-1933 

# 2024-04-10
- Should be ready to merge
  * https://github.com/kieker-monitoring/kieker/pull/546 
  * https://github.com/kieker-monitoring/kieker/pull/544 
  * https://github.com/kieker-monitoring/kieker/pull/533 
- Spring: Interceptors still don’t work for spring boot, because they don’t select the methods → Is there something missing?
- There is a security vulnerability: https://kieker-monitoring.atlassian.net/browse/KIEKER-1982 
- Duplicated publishing information necessary? https://kieker-monitoring.atlassian.net/jira/software/c/projects/KIEKER/issues/KIEKER-1979?