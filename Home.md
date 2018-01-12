Welcome to the jetty-kakfa-producer wiki!

# h1. Building the server with zookeeper dependencies:

## h2. Download the zookeeper server from T

## h2. Create the zookeeper config files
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