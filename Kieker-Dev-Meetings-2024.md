# 17.7.2024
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