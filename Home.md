Welcome to the jetty-kakfa-producer wiki!

# h1. Building the server with zookeeper dependencies:

## h2. Download the zookeeper server from this location and execute the following commands

```
mdkir ~/Applications/; wget <<URL>> ~/Application
tar -xvzf zkserver.tgz
mv ./zknode1 ~/Application/zknode1

for i in 2 3 4 5
do
mkdir ~/Application/zknode$i
cp -R ~/Application/
done


```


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