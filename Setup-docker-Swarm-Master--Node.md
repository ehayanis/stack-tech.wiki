* Create Swarm master:

docker-machine create -d digitalocean --swarm --swarm-master --swarm-discovery="consul://${KV_IP}:8500" --engine-opt="cluster-store=consul://${KV_IP}:8500" --engine-opt="cluster-advertise=eth1:2376" master

* Create Swarm slave:

docker-machine create -d digitalocean --swarm --swarm-discovery="consul://${KV_IP}:8500" --engine-opt="cluster-store=consul://${KV_IP}:8500" --engine-opt="cluster-advertise=eth1:2376" slave



docker run -d -p 10.132.32.28:4000:4000 swarm manage -H :4000 --replication --advertise 10.132.32.28:4000 consul://10.132.3.59:8500
docker run -d swarm join --advertise=10.132.32.28:2375 consul://10.132.3.59:8500