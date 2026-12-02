# Big Data Project: TPCx-AI on Hadoop

Course project (Yonsei, Big Data). Objective: generate the TPCx-AI data,
store it in our file system (HDFS), and query it on demand. We  run **use case 1**. Details on the usecase 1 can be found in `./workload/README.md`.

> `TPCXAI_README.md` in this folder is the original TPCx-AI kit README. This file
> (`README.md`) is ours.

## What is (and is not) in this repository

This repo contains only **our work and the small text files of the kit**
(scripts, configs, Python/Scala sources). It does **not** contain:

| Not committed                                      | Why                                              | Where to get it                  |
|----------------------------------------------------|--------------------------------------------------|----------------------------------|
| Kit binaries (`*.jar`, `*.h5`, `*.bin`, `lib/`, dictionary models) | ~800 MB; GitHub rejects files > 100 MB | Official TPCx-AI download (below) |
| Generated data (`*.csv`, `*.parquet`, `output/`, ...) | Reproducible, large                             | Generate it (below)              |
| HDFS state, logs, Spark scratch                    | Local to each machine                            | Created when you run things      |

See `.gitignore` for the full list.

## 1. Download the TPCx-AI benchmark (required before anything else)

Everyone must download the kit themselves. The repo alone will not work.

1. Download **TPCx-AI v2.0.0** from the TPC website (<https://www.tpc.org/tpcx-ai/>),
   accepting the EULA (see `EULA.txt` in the kit).
2. Extract it. You get a folder named `tpcx-ai-v2.0.0`.

## 2. Set up the git repo inside the kit folder

The git repo lives **inside** `tpcx-ai-v2.0.0/`, so the repo root is the kit root.

**First time (clone into the extracted kit):** the folder is not empty, so a plain
`git clone` fails. Do this from inside the extracted `tpcx-ai-v2.0.0/` instead:

```bash
cd tpcx-ai-v2.0.0
git init -b main
git remote add origin <REPO_URL>
git fetch origin
git checkout -f main        # takes our versions of tracked files; ignored binaries stay untouched
```

`checkout -f` overwrites tracked files in the kit with the versions in the repo
(our edited scripts/configs). Untracked and ignored files, which include the big
binaries you just downloaded, are left alone.

Never `git add -f` a file matched by `.gitignore`. Before pushing, check that
`du -sh .git` is small (a few MB).

## 3. Prerequisites

- Java 17, Python 3.6+ (3.9 tested), `conda`, `sbt` on the `PATH` (see kit `README.md`)
- Hadoop (HDFS) running locally or on the cluster
- Run `./setup-python.sh` (single node) or `./setup-spark.sh` (Spark) once

## 4. Generate the data

Settings live in `setenv.sh` (committed). The scale factor is the dataset size
in GB:

```bash
export TPCxAI_SCALE_FACTOR=1
```

Generate and run use case 1 (parts of the benchmark only; the result is not a
valid official TPC run, which is fine for us):

```bash
./bin/tpcxai.sh -h                                  # list options
./bin/tpcxai.sh -c driver/config/default.yaml -uc 1 -sf 1 -v
```

Generated files appear under `output/` (git-ignored).

## 5. Store in HDFS and query

We used two different systems to test both scaling out (Using multiples commodity machines) and scaling up (Increasing the resources of one machine).

### Common Steps

[Source for the commands](https://www.tutorialspoint.com/hadoop/hadoop_enviornment_setup.htm)

- Create a hadoop user
```text
$ su 
   password: 
# useradd hadoop 
# passwd hadoop 
   New passwd: 
   Retype new passwd 
```
- Create ssh key
```text
$ ssh-keygen -t rsa 
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys 
$ chmod 0600 ~/.ssh/authorized_keys 
```
- Installing Java
- Setting up JavaHome
```text
export JAVA_HOME=/usr/local/jdk1.7.0_71 
export PATH=$PATH:$JAVA_HOME/bin 
```
- Downloading Hadoop
```text
$ su 
password: 
# cd /usr/local 
# wget http://apache.claz.org/hadoop/common/hadoop-2.4.1/ 
hadoop-2.4.1.tar.gz 
# tar xzf hadoop-2.4.1.tar.gz 
# mv hadoop-2.4.1/* to hadoop/ 
# exit 
```

### Pseudo Distributed system (Scaling up)
- Configure the hosts in `/etc/hosts`:

```xml
<configuration>
   <property>
      <name>fs.defaultFS</name>
      <value>hdfs://localhost:9000</value> 
   </property>
</configuration>
```

- Configure `hdfs-site.xml`:
```xml
<configuration>
   <property>
      <name>dfs.replication</name>
      <value>1</value>
   </property>
    
   <property>
      <name>dfs.namenode.name.dir</name>
      <value>/opt/hadoop/data/namenode </value>
   </property>
    
   <property>
       <name>dfs.datanode.data.dir</name> 
      <value>/opt/hadoop/data/datanode </value> 
   </property>
</configuration>
```

- Configure `yarn-site.xml`:
```xml
<configuration>
   <property> 
      <name>mapreduce.framework.name</name>
      <value>yarn</value>
   </property>
</configuration>
```


#### Benchmark setup
To mimic scaling up we used yarn configuration to change the number of cores and the amount of allocated RAM.

Choosing the number of cores.
```text
--executor-cores X 
```
Limiting the RAM.
```text
-executor-memory <X>G
```
### Distributed system (Scaling out)
![Distributed_system](./images/hadoop_two_laptop_cluster_setup.png)

- Set up a Tailscale network between both machines.
- Configure the hosts in `/etc/hosts`:

```text
100.x.x.A  vini-master
100.x.x.B  jon-worker
```

> Replace the example addresses above with the actual Tailscale IP addresses for each machine.

IP addresses shown here are assigned by Tailscale and may vary between deployments.

- Allow Tailscale through the firewall.
```text
sudo ufw allow in on tailscale0
```
- Configure the hosts in `/etc/hosts`:

```xml
<configuration>
   <property>
      <name>fs.defaultFS</name>
      <value>hdfs://vini-master:9000</value> 
   </property>
</configuration>
```
- Configure `hdfs-site.xml`:
```xml
<property><name>dfs.replication</name><value>1</value></property>
<property><name>dfs.namenode.block-placement-policy.default.prefer-local-node</name><value>false</value></property>
<property><name>dfs.datanode.hostname</name><value>vini-master</value></property>  <!-- or jon-worker depending on the machine -->
```

- Configure `yarn-site.xml`:
```xml
<property><name>yarn.resourcemanager.hostname</name><value>vini-master</value></property>
<property><name>yarn.nodemanager.hostname</name><value>vini-master</value></property>  <!-- or jon-worker depending on the machine-->
<property><name>yarn.nodemanager.resource.memory-mb</name><value>4096</value></property>
<property><name>yarn.nodemanager.resource.cpu-vcores</name><value>4</value></property>
<property><name>yarn.nodemanager.aux-services</name><value>mapreduce_shuffle</value></property>
```

#### Running services

##### vini-master
```text
hdfs --daemon start namenode
hdfs --daemon start datanode
yarn --daemon start resourcemanager
yarn --daemon start nodemanager
```

##### jon-worker
```text
hdfs --daemon start datanode
yarn --daemon start nodemanager
```
# Running the benchmark
```text
chmod +x Full_TPCx-AI_Benchmarkrun.sh #Olnly the first time
./Full_TPCx-AI_Benchmarkrun.sh
```