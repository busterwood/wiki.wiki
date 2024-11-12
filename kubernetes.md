kubernetes (k8s) is a distributed Operating System.

# OS terms in k8s

| OS | k8s |
|----|-----|
| You run a program on a "server" | You run container(s), known as [Pods](https://kubernetes.io/docs/concepts/workloads/pods/), on one or more [nodes](https://kubernetes.io/docs/concepts/architecture/nodes/) |
| A running program is a "process" | A running program is a [workload](https://kubernetes.io/docs/concepts/workloads/) |
| Background programs, typically started on boot, known as "daemons" | Background programs are [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) and run on all (or matching) nodes |
| You can schedule programs using "cron" | You schedule jobs using [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) |

# Workload types

* [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) is used for managing stateless workloads, e.g. a webserver that queries a database.
* [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) is used for workloads that need to manage files on a [volume](https://kubernetes.io/docs/concepts/storage/volumes/), e.g. a database.
* [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) are batch jobs that run once ([CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) run repeatedly)

There is an additional type, [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/), but you usually define a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) an lets that manage ReplicaSets for you.