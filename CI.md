This repository uses [Gitlab CI](https://about.gitlab.com/product/continuous-integration/) for the continuos integration:

* Every push in `master` triggers an iteration in the [meta-perf-browser](https://gitlab.com/saavedra.pablo/meta-perf-browser) in Gitlab
* Every push in `rocko` triggers an iteration in the [meta-perf-browser](https://gitlab.com/saavedra.pablo/meta-perf-browser) in Gitlab
* A nightly test is executed every single night using the latests commited changes in `master` of [Wekbit on Github](https://github.com/WebKit/webkit)
* You can see the current status: [Current status](https://gitlab.com/saavedra.pablo/meta-perf-browser/pipelines?scope=branches&page=1)
* All the tests history is available: [Pipelines](https://gitlab.com/saavedra.pablo/meta-perf-browser/pipelines)
* Finally, you a fancy evolution of the CI using the availables [Gitlab CI charts](https://gitlab.com/saavedra.pablo/meta-perf-browser/pipelines/charts)