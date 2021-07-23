## Running Kubemark perf test
This blog records how k8s v1.21 is perf-tested using the kubemark cluster, targeting 100 hollow nodes of density-30 test.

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

export KUBE_CONTROLLER_EXTRA_ARGS="--kube-api-qps=100 --kube-api-burst=150"
export KUBE_SCHEDULER_EXTRA_ARGS="--kube-api-qps=200 --kube-api-burst=300"
export KUBE_APISERVER_EXTRA_ARGS="--max-mutating-requests-inflight=20000 --max-requests-inflight=40000"

# if leader-elect is to disable,
export KUBE_CONTROLLER_EXTRA_ARGS="${KUBE_CONTROLLER_EXTRA_ARGS} --leader-elect=false"
export KUBE_SCHEDULER_EXTRA_ARGS="${KUBE_SCHEDULER_EXTRA_ARGS} --leader-elect=false"

./cluster/kube-up.sh 
./test/kubemark/start-kubemark.sh
```

for the record, below are variants targeting 15K hollow nodes:
```
export KUBEMARK_NUM_NODES=15000 NUM_NODES=160
export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB MASTER_SIZE=n1-highmem-96
export NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB
unset PREEMPTIBLE_NODE
export LOGROTATE_FILES_MAX_COUNT=200 LOGROTATE_MAX_SIZE=200M
```

### Run perf suite
```
export LOG_DIR=/home/${USER}/logs/perf-test/gce-100/${RUN_PREFIX}
mkdir -p ${LOG_DIR}

cd ~/arktos/perf-tests/clusterloader2/
nohup ./cmd/clusterloader --nodes=100 --provider=kubemark --kubeconfig=/home/${USER}/kubernetes/test/kubemark/resources/kubeconfig.kubemark --report-dir=${LOG_DIR} --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/disable_pvs.yaml > ${LOG_DIR}/perf-run.log  2>&1  &
```

### Collect test result & logs
```
cd ~/logs/perf-test/gce-100/hwtest-0708-100
tail -f perf-run.log
```

* master component logs
 
given kubemark master host name as foo-kubemark-master,
```
mkdir -p ${LOG_DIR}/kubemark-master-logs/
cd kubemark-master-logs/
gcloud compute scp foo-kubemark-master:/var/log/kube* .
```

* Hollow-node kubelet log

Split into 2 parts: real stdout output, and stderr output.
hollow-kubelet log (stdout) is redirected to /var/log/kubelet-$(NODE_NAME).log on the minion nodes. Make sure you have sufficient permission in order to fetch it. stderr can be triivially fetch using kubectl tool.
```
mkdir -p ${LOG_DIR}/hollow-node-logs/
cd ~/kubernetes/
gcloud compute scp --tunnel-through-iap --zone us-central1-b ${RUN_PREFIX}-minion-group-xxxx:/var/log/kubelet-hollow-node-xxxx.log . 
cd ~/kubernetes/
./cluster/kubectl.sh logs -n kubemark hollow-node-xxxxx hollow-kubelet > ${LOG_DIR}/hollow-node-logs/hollow-node-xxxxx.log
```

* Save Prometheus data

If Prometheus is enabled and has collected various metrics from components, it is wise to save its data.
```
cd ${LOG_DIR}
gcloud compute ssh foo-kubemark-master --command 'curl -XPOST http://localhost:9090/api/v1/admin/tsdb/snapshot'
gcloud compute ssh foo-kubemark-master --command 'cd /etc/srv/kubernetes/prometheus-2.2.1.linux-amd64/data/; sudo tar -czf prometheus_data_kubemark.gz snapshots/'
gcloud compute scp foo-kubemark-master:/etc/srv/kubernetes/prometheus-2.2.1.linux-amd64/data/prometheus_data_kubemark.gz .
```

* periodical pprof data collection

Sometimes it is desired to collect pprof data (cpu, memory, mutex...) for various master components (api-server, KCM, scheduler...). Below is one way to save pprof data every 30 minutes:
```bash
CURRENTTIME=`date +"%Y-%m-%d-%T"`
curl http://127.0.0.1:8080/debug/pprof/profile   -o apiserver-profile-${CURRENTTIME}.pprof
curl http://127.0.0.1:8080/debug/pprof/heap      -o apiserver -heap-${CURRENTTIME}.pprof
curl http://127.0.0.1:8080/debug/pprof/goroutine -o apiserver-goroutine-${CURRENTTIME}.pprof
curl http://127.0.0.1:8080/debug/pprof/mutex     -o apiserver-mutex-${CURRENTTIME}.pprof
curl http://127.0.0.1:8080/pprof/block           -o apiserver-block-${CURRENTTIME}.pprof
curl http://127.0.0.1:8080/pprof/threadcreate    -o apiserver-threadcreate-${CURRENTTIME}.pprof
```

These pprof files can be analyzed by go tool, e.g. ```go tool pprof ./apiserver-profile-2021-07-21-19\:30\:05.pprof```

### Misc Issues
* kubelet cannot register when --leader-elect=false is set to KCM + Sched

```
./cluster/kubectl.sh create clusterrolebinding my-master-kubelet --clusterrole=system:node --user=kubelet
./cluster/kubectl.sh create clusterrolebinding my-node-kubelet --clusterrole=system:node-bootstrapper --group=system:nodes
# ./cluster/kubectl.sh create clusterrolebinding my-kubelet-bootstrap --clusterrole=system:node-bootstrapper --user=kubelet-bootstrap
./cluster/kubectl.sh create clusterrolebinding my-node-newcsr --clusterrole system:certificates.k8s.io:certificatesigningrequests:nodeclient --group system:nodes 
```

not sure why leader-elect=false makes RBAC settings missing. Anyway, kubelet (node) needs to have access to resources of node + system:certificates.k8s.io:certificatesigningrequests. See [kubelet TLS bootstrapping](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet-tls-bootstrapping/) for more details.

* to save etcd snapshot

```
ETCDCTL_API=3 ./etcdctl --cacert /etc/srv/kubernetes/pki/etcd-apiserver-ca.crt --cert /etc/srv/kubernetes/pki/etcd-a
piserver-client.crt --key /etc/srv/kubernetes/pki/etcd-apiserver-client.key snapshot save /tmp/etcd-snapshot.db
```