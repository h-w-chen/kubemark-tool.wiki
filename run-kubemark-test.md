## Running Kubemark perf test
This blog records how k8s v1.21 is perf-tested using the kubemark cluster.

Some env vars are inspired by [Running arktos scale-out kubemark](https://github.com/sonyafenge/arktos-tool/blob/master/perftools/Howtorunperf-tests-scaleout.md).

golang v1.16.5, as required by k8s 1.2x

### Build the k8s binaries
```bash
make clean
make quick-release
```

### Prepare the perf test tool and artifacts
* get tool source code
```
go git https://github.com/kubernetes/perf-tests.git
ln -s perf-tests ~/go/src/k8s.io/
git reset --hard d9a552b4f2e00dfc4c12e74eddae0a5e10aeed71
```
* build tool
```
cd ~/go/src/k8s.io/perf-tests/cmd
GO111MODULE=off go build -o clusterloader
```
* ensure consistent test artifacts
we will use whatever arktos perf test uses, perf-tools/clusterloader2/testing/; we will copy over the built tool there.
```
cd
git clone https://github.com/CentaurusInfra/arktos.git
cp ~/go/src/k8s.io/perf-tests/clusterloader2/cmd/clusterloader ~/arktos/perf-tests/clusterloader2/cmd/
```

### Setting up kubemark test cluster


### run perf suite

### look at test results