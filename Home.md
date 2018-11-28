Welcome to the poc-tracing-zipkin wiki!

<h1>Rodar Servidor Zipkin</h1>

Entrar no diretório "docker-zipkin-master" e rodar o comando docker-compose up

mais informaçoes em: https://github.com/openzipkin/docker-zipkin



Para rodar o projeto com Jaeger deve rodar os servidores:
<la>
<li> <b> Kafka => </b> docker run -p 2181:2181 -p 9092:9092 -e SERVICE_9092_NAME=kafka-transacional -e ZOOKEEPER_ADDRESS=localhost:2181 -e SERVICE_2181_NAME=kafka-transacional-zookeeper  -e ADVERTISED_HOST=localhost -e KAFKA_ADVERTISED_HOST_NAME=localhost -e ADVERTISED_PORT=9092 -e KAFKA_ZOOKEEPER_CONNECT=localhost:2181  docker-registry.saqueepague.local:5000/tools/kafka/messageria:1.0.1 </li>

<li> <b> Jaeger => </b> docker run -d --name jaeger  -e COLLECTOR_ZIPKIN_HTTP_PORT=9411  -p 5775:5775/udp  -p 6831:6831/udp  -p 6832:6832/udp  -p 5778:5778  -p 16686:16686  -p 14268:14268  -p 9411:9411  jaegertracing/all-in-one:1.7 </li>
<li> <b> Jaeger com Cassandra => </b> >docker run -d --name jaeger --link some-cassandra:cassandra -e SPAN_STORAGE_TYPE=cassandra -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 -p 5775:5775/udp -p 6831:6831/udp -p 6832:6832/udp -p 5778:5778 -p 16686:16686 -p 14268:14268 -p 9411:9411 jaegertracing/jaeger-cassandra-schema </li>
<li> <b> Elasticsearch => </b> docker run -p 9200:9200 -p 9300:9300 -e discovery.type=single-node -e http.host=0.0.0.0 -e transport.host=0.0.0.0 -e xpack.security.enabled=false -e node.ingest=true -e network.host=0.0.0.0 -e http.publish_host=172.29.147.119 docker.elastic.co/elasticsearch/elasticsearch:5.6.8 </li>
<li><b>Apache Cassandra => </b> docker run -p 9042:9042 --name some-cassandra -d cassandra </li>
</la>
<br>

<b>Portal UI Jaeger:</b>

http://localhost:16686/search

<br>
<b>subindo a aplicaçao, tera dois tipos de request</b>
<br>
uma requisição:
http://localhost:8001/saqueepague/primeira-requisicao

duas requisições:
http://localhost:8001/saqueepague/encadeamento



Referências:
<br>
https://www.jaegertracing.io/docs/1.8/
<br>
https://github.com/jaegertracing/jaeger-client-java/tree/master/jaeger-core
<br>
https://github.com/opentracing-contrib/java-spring-jaeger
<br>
https://sematext.com/blog/jaeger-vs-zipkin-opentracing-distributed-tracers/
<br>
https://www.thoughtworks.com/radar/platforms/opentracing
<br>
https://github.com/opentracing-contrib/java-kafka-client
<br>
https://github.com/spring-projects/spring-kafka/blob/master/spring-kafka/src/main/java/org/springframework/kafka/listener/KafkaMessageListenerContainer.java
<br>
https://www.baeldung.com/tracing-services-with-zipkin
<br>
https://github.com/openzipkin/docker-zipkin
<br>
https://howtodoinjava.com/spring-cloud/spring-cloud-zipkin-sleuth-tutorial/
<br>
https://spring.io/blog/2016/02/15/distributed-tracing-with-spring-cloud-sleuth-and-spring-cloud-zipkin
<br>
https://medium.com/oracledevs/setup-a-distributed-tracing-infrastructure-with-zipkin-kafka-and-cassandra-d0a68fb3eee6
<br>
https://docs.spring.io/autorepo/docs/spring-cloud-stream-binder-kafka-docs/1.1.0.BUILD-SNAPSHOT/reference/htmlsingle/
<br>
https://github.com/spring-cloud/spring-cloud-sleuth/issues/1001

Cassandra:
https://hub.docker.com/_/cassandra/
