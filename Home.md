Welcome to the jetty-kakfa-producer wiki!

# Intro
The jetty server is dependent on zookeeper servers running on various port on localhost
For this reason you need to start zookeeper on local host on various ports. 

## Download the zookeeper server from this location and execute the following commands
[zkserver.tgz](https://github.com/dhawangayash/jetty-kakfa-producer/blob/curator/zkserver.tgz)

```
mdkir ~/Application/
curl -O ~/Application/zkserver.tgz https://github.com/dhawangayash/jetty-kakfa-producer/blob/curator/zkserver.tgz
cd ~/Application; tar -xvzf zkserver.tgz

for i in 2 3 4 5
do
mkdir ~/Application/zknode$i
cp -R ~/Application/zknode1/* ~/Application/zknode$i/
done

```

## Create the zookeeper ID files at /tmp location
```
for i in 1 2 3 4 5
do
mkdir /tmp/zookeeperData$i
pushd /tmp/zookeeperData$i > /dev/null
touch myid
cat << EOF > myid
$i
EOF
echo " === file name /tmp/zookeeperData$i/myid ==="
cat /tmp/zookeeperData$i/myid
popd > /dev/null
done
```

## Go to each zookeeper server config and modify the port to the unique port number so as to enable local run
This step is necessary to check if zookeeper was running on separate ports in local system.
```
vim -o /Applications/zknode1/bin/../conf/zoo.cfg ~/Applications/zknode2/bin/../conf/zoo.cfg ~/Applications/zknode3/bin/../conf/zoo.cfg ~/Applications/zknode4/bin/../conf/zoo.cfg ~/Applications/zknode5/bin/../conf/zoo.cfg
```

## Check if the zookeeper servers running on local are going to run in different ports
```
for i in 1 2 3 4 5
do
pushd ~/Applications/zknode$i/conf > /dev/null
echo "=== file name ~/Applications/zkNode$i/conf ==="
cat ~/Applications/zknode$i/conf/zoo.cfg
popd > /dev/null
done
```


## Start the zookeeper server on various ports
```
for node in 1 2 3 4 5
do
pushd ~/Applications/zknode${node} > /dev/null
echo " === `pwd` === "
nohup ./bin/zkServer.sh start 2>&1 | tee /tmp/zkServer${node}.log
popd > /dev/null
done
```

## The way to test if zookeeper is running 
```
$>  ps -ef | grep java   
# This should show you 5 zookeeper servers running in parallel...
```

## Starting the jetty server requires the following command:

```
java -jar target/jetty-server-0.0.1-20171103_192221-jar-with-dependencies.jar com.jetty.server.JettySinkServer -zkServers localhost:2181 localhost:2182 localhost:2183 localhost:2184 localhost:2185
```



## To connect to zookeeper you can use the zkcli shell

```
$ cd ~/Application/zknode1
$ ./zknode1/bin/zkCli.sh
[zk: localhost:2181(CONNECTED) 0] create /ua_client_list client1,client2
[zk: localhost:2181(CONNECTED) 2] update /ua_client_list client1,client2,client3
[zk: localhost:2181(CONNECTED) 4] get /ua_client_list
client1,client2,client3

```