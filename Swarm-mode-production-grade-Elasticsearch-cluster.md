Using Docker 1.12's swarm mode you can create a properly scalable cluster that has these features:

* Proper minimum number of master nodes
* Proper minimum number of data nodes
* Master nodes distinct from data nodes, so each type can be scaled appropriately. *You'll tend to have a very large number of data nodes*
* Dedicated gateway nodes to enable HTTP access
* Two gateway nodes to enable rolling upgrades with zero downtime

```
docker network create \
  --driver overlay \
  es

docker service create \
  --name es_master \
  --network es \
  --endpoint-mode=dnsrr \
  --replicas 3 \
  --env TYPE=MASTER \
  --env DISCOVER_TRANSPORT_IP=eth0 \
  --env UNICAST_HOSTS=es_master \
  --env MIN_MASTERS=2 \
  itzg/elasticsearch

docker service create \
  --name es_data \
  --network es \
  --replicas 3 \
  --update-delay 2m \
  --env TYPE=DATA \
  --env DISCOVER_TRANSPORT_IP=eth0 \
  --env UNICAST_HOSTS=es_master \
  itzg/elasticsearch

docker service create \
  --name es_gateway \
  --publish 9200:9200 \
  --network es \
  --replicas 2 \
  --env TYPE=GATEWAY \
  --env DISCOVER_TRANSPORT_IP=eth0 \
  --env DISCOVER_HTTP_IP=eth2 \
  --env UNICAST_HOSTS=es_master \
  itzg/elasticsearch
```

and you'll get this beauty:

```
  "nodes": {
    "-MdVIdPmSsuCYeVwTjyDlQ": {
      "name": "Master Khan",
      "transport_address": "10.0.2.4:9300",
      "attributes": {
        "data": "false",
        "master": "true"
      }
    },
    "0e6k6rtIQ52t3UAx1XcWOQ": {
      "name": "Bloodstorm",
      "transport_address": "10.0.2.2:9300",
      "attributes": {
        "data": "false",
        "master": "true"
      }
    },
    "8wkZ_-1vRDCDlqCoKsyHyg": {
      "name": "Arnim Zola",
      "transport_address": "10.0.2.9:9300",
      "attributes": {
        "data": "false",
        "master": "false"
      }
    },
    "ubLYVPUMSYW4RhAOnRmb2A": {
      "name": "Overrider",
      "transport_address": "10.0.2.7:9300",
      "attributes": {
        "master": "false"
      }
    },
    "lrDvxkVKQdev8Ge96OE1cQ": {
      "name": "Black Jack Tarr",
      "transport_address": "10.0.2.3:9300",
      "attributes": {
        "data": "false",
        "master": "true"
      }
    },
    "bdXBC1lqRoe0wnnwIKy5QA": {
      "name": "Hydro",
      "transport_address": "10.0.2.10:9300",
      "attributes": {
        "data": "false",
        "master": "false"
      }
    },
    "jMeqimkpRpaJxB1iACepzw": {
      "name": "Volstagg",
      "transport_address": "10.0.2.6:9300",
      "attributes": {
        "master": "false"
      }
    }
  }
```