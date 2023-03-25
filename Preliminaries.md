# Install cassaandra DB
<pre><code>
sudo snap install docker
docker ps    # Check Docker status, see comment below
docker run --name cassandra-docker -d -e CASSANDRA_CLUSTER_NAME="OAI HSS Cluster" \
      -e CASSANDRA_ENDPOINT_SNITCH=GossipingPropertyFileSnitch \
      mosaic5gecosys/cassandra-m5g:1.0  # Create a cassandra container for the HSS
docker exec -it cassandra-docker bash # Start an interactive session
nodetool status                       # Check the Cassandra status
cqlsh --file ./oai_db.cql 172.17.0.2  # Install the oai_db database</code></pre>

