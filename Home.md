``` wget https://github.com/jvm-profiling-tools/async-profiler/releases/download/v2.7/async-profiler-2.7-linux-x64.tar.gz
kubectl cp async-profiler-2.7-linux-x64.tar.gz pod-my-app:/tmp
kubectl exec -ti pod-my-app -- bash
$ tar xvf /tmp/async-profiler-2.7-linux-x64.tar.gz
$ /tmp/async-profiler-2.7-linux-x64/profiler.sh -d 60 -e cpu -f /tmp/profile-cpu.html 1
$ exit
kubectl cp pod-my-app:/tmp/profile-cpu.html ./profile-cpu.html
```