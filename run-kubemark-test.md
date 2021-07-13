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
```
cd ~/kubernetes/
export RUN_PREFIX=hwtest-0708-100
export KUBE_GCE_ZONE=us-central1-b
export KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX}
export KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_NETWORK=${RUN_PREFIX}

export KUBEMARK_NUM_NODES=100 NUM_NODES=2
export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB MASTER_SIZE=n1-highmem-8
export NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=200GB
export PREEMPTIBLE_NODE=true

export ETCD_QUOTA_BACKEND_BYTES=8589934592 
export LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M 
export TEST_CLUSTER_LOG_LEVEL=--v=2 HOLLOW_KUBELET_TEST_LOG_LEVEL=--v=2 

./cluster/kube-up.sh 
./test/kubemark/start-kubemark.sh
```

### Run perf suite
```
mkdir -p ~/logs/perf-test/gce-100/${RUN_PREFIX}

sonyali@sonyadev4:~/go/src/k8s.io/arktos$ SCALEOUT_TEST_TENANT=arktos RUN_NAME=etcd343-0312-1x500 TENANT_PERF_LOG_DIR=/home/sonyali/logs/perf-test/gce-500/arktos/${RUN_NAME}/${SCALEOUT_TEST_TENANT} nohup perf-tests/clusterloader2/run-e2e.sh --nodes=500 --provider=kubemark --kubeconfig=/home/sonyali/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-proxy --report-dir=${TENANT_PERF_LOG_DIR} --testconfig=testing/density/config.yaml --testconfig=testing/load/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${TENANT_PERF_LOG_DIR}/perf-run.log  2>&1  &
```

### Collect test results