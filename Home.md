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

## Create the zookeeper config files at /tmp location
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
