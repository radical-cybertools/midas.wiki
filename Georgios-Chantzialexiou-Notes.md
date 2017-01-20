###Meeting: 6th January 2017
--------------------------

- Spark - wokers. Check when the workers are registered  make sure that the whole cluster started running.
- Break down timings. Time to Download Spark, Time to start cluster.
- Same for kafka brokers. Query brokers via pykafka to find out that the brokers are registered on zookeeper
- Experiments: spark & kafka startup time, throuput, latency.


##comments
----------
- Lm_details are not available before  pilot is active, thus I can’t submit a CU because I need the zk and the broker’s url 
- pykafka framework consumer doesn’t work, producer do work though
kafka_consumer is bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
 —bootstrap-server doesn’t work on stampede, not recognized
- I managed to start a consumer using zk  
- direct stream using spark works fine.
- Kafka client from confluent:
https://github.com/confluentinc/confluent-kafka-python (from kafka website). Is this a good idea?

--
- <del> Trying to run multi broker setup..
kafka.common.KafkaException: Socket server failed to bind to c557-901:9095: Cannot assign requested address. (DONE) <del>

- login2.stampede(143)$ cat spark-tg829618-org.apache.spark.deploy.worker.Worker-1-c557-703.stampede.tacc.utexas.edu.out | grep daemon
17/01/06 14:44:45 INFO Worker: Started daemon with process name: 84879@c557-703.stampede.tacc.utexas.edu
- This is how i checked what time the workers stated and all started the same time (Checked with: 16,32,64 cores)

-spark startup times: https://github.com/radical-cybertools/midas/blob/master/streaming/direct_wordcount/spark_startup.csv




###Meeting: 13th January 2017
--------------------------


- In order to tackle the memory issue of leaflet finder, I worked on a new version where I calculate the connected components in parallel I gradually join them.

- <del>I found an error in rp-spark. We set the wrong python in PYSPARK_PYTHON and the system can't locate the python modules that are loaded. View ticket [here](https://github.com/radical-cybertools/radical.pilot/issues/1184) (DONE)  <del>
- WIP: I am running experiments to calculate the total time of completion of the new approach.
source code: https://github.com/radical-cybertools/midas/tree/master/leaflet_finder/Spark/Spark-par-cc


meeting
---------

- study page 42 and start working on this use case
https://docs.google.com/presentation/d/14IkSjTcZeo03tdiEncmCpn4mzSQsa7oBaKQ2fjXWCNc/edit
- study training from sc'15
here: https://github.com/radical-cybertools/supercomputing2015-tutorial
and here: https://github.com/radical-cybertools/sc15-examples-devel


work
-------------

- Total Time to Completion of leaflet finder  is faster if I  import numpy in every rdd.  (example: 1024 cores takes 4 minutes, and if I remove the import command takes 7) 
- work on trace analysis using this tool: https://github.com/kayousterhout/trace-analysis




###Meeting: 20th January 2017
------------------------------

sc 2017
- reduce slides to 12-15.
- change distance calculation to cdist
- try the same leaflet finder experiments on comet, and also try different partitions.
- streaming experiments










