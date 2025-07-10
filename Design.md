Welcome to the StackFlowServer wiki!

A) PlainText Basic Design

```plaintext

+-------------------+
|      Client       |
+--------+----------+
         |
         v
+--------+----------+
|     API Layer     |  ← REST/gRPC endpoint
+--------+----------+
         |
         v
+--------+----------+
|   Orchestrator    |  ← Decide qué tipo de job es
+--------+----------+
         |
   +-----+------+------------------------------+
   |            |                              |
   v            v                              v
+----------+  +----------------+     +--------------------+
| Kafka 📨  |  | RabbitMQ 📬    |     | Monitoring UI 📊   |
| (Batch)  |  | (Stream/UI)    |     | (Grafana/Prometheus)|
+----+-----+  +--------+-------+     +---------------------+
     |                 |        
     v                 v        
+----+-----+     +-----+-----+
| Batch     |     | Stream   |   ← Microservicios desacoplados
| Processor |     | Processor|
+----+-----+     +-----+-----+
     |                 |
     v                 v
+----+-----------------+----+
|         Worker            |  ← Ejecuta tareas y usa stack
+----+-----------------+----+
     |                 |
     |   Ejecuta RPN   |
     v                 v
+---------------------------+
|         RPNStack          |  ← push, pop, apply
+-------------+-------------+
              |
   +----------+----------+
   |                     |
   v                     v
+-------------+   +---------------+
|  MerLabCore  |   |   ML Core     | ← Servicios externos
| (Stats, NN)  |   | (PyTorch/TF)  |
+-------------+   +---------------+
       |
       v
+--------------+
| Archiving DB | ← PostgreSQL, MongoDB, etc.
+--------------+
```

PlainText Diagram

B) Plaintext (ASCII-art simplificado)

```plaintext
+----------------+
|   RPNStack     |
+----------------+
| +push()        |
| +pop()         |
| +peek()        |
| +apply()       |
| +serialize()   |
| +deserialize() |
+----------------+
        |
        | contains
        |
      * v
+-------------------+
|  StackElement     |
+-------------------+
| +id: String       |
| +type: String     |
| +value: Object    |
+-------------------+

        |
        | uses
        |
      * v
+-------------------+
|   Operation       |
+-------------------+
| +apply(stack)     |
| +validate(stack)  |
+-------------------+

        |
        | snapshot
        |
      1 v
+----------------------------+
|        Scenario            |
+----------------------------+
| +id: String                |
| +name: String              |
| +stackSnapshot: RPNStack   |
| +parameters: Map           |
| +results: Map              |
| +timestamp: Date           |
| +save()                    |
| +load()                    |
| +run()                     |
| +compare(other: Scenario)  |
+----------------------------+
```

C) Plaintext (ASCII-art simplificado)
```plaintext
+---------------------+
|     APILayer        |
|  +exposeREST()      |
|  +runScript()       |
+----------+----------+
           |
           v
+---------------------+
|   Orchestrator      |
| +scheduleJob()      |
| +triggerEvent()     |
| +runBatch()         |
+--+---+---+---+---+--+
   |   |   |   |   |
   v   v   v   v   v
+-----+  +--------+  +------------+  +----------+  +--------------+
|Plugin|  |Monitor|  |DBAdapter |  |MLCore   |  |ScenarioManager|
|Manager| |+log() |  |+getConn()|  |<<mod>>  |  |+saveScenario()|
|+load  | |+report|  |+close()  |  |        |  |+loadScenario() |
|+unload| |+metrics| |         |  |        |  |+runScenario()  |
+-------+ +--------+ +---------+  +--------+  +---------------+
                                           |
                                           v
                                   +--------------+
                                   | MerLabCore   |
                                   | <<library>>  |
                                   +--------------+

```
**Packages**

| **Package**                                      | **Implemented** | **Tested** |
|--------------------------------------------------|-----------------|------------|
| com.merlab.stackflow                             |                 |            |
| com.merlab.stackflow.api.dto                     |                 |            |
| com.merlab.stackflow.api.exception               |                 |            |
| com.merlab.stackflow.api.jms                     |                 |            |
| com.merlab.stackflow.api.mapper                  |                 |            |
| com.merlab.stackflow.api.rest                    |                 |            |
| com.merlab.stackflow.api.websocket               |                 |            |
| com.merlab.stackflow.config                      |                 |            |
| com.merlab.stackflow.config.mcp                  |                 |            |
| com.merlab.stackflow.core                        |                 |            |
| com.merlab.stackflow.datamanager                 |                 |            |
| com.merlab.stackflow.db                          |                 |            |
| com.merlab.stackflow.llm                         |                 |            |
| com.merlab.stackflow.memory                      |                 |            |
| com.merlab.stackflow.merlabcore                  |                 |            |
| com.merlab.stackflow.mlcore                      |                 |            |
| com.merlab.stackflow.monitoring                  |                 |            |
| com.merlab.stackflow.orchestrator               |                 |            |
| com.merlab.stackflow.persistence.dao.bean        |                 |            |
| com.merlab.stackflow.persistence.dao.local       |                 |            |
| com.merlab.stackflow.persistence.dao.memory      |                 |            |
| com.merlab.stackflow.persistence.entity          |                 |            |
| com.merlab.stackflow.resources                   |                 |            |
| com.merlab.stackflow.service                     |                 |            |
| com.merlab.stackflow.service.impl                |                 |            |
| com.merlab.stackflow.signals                     |                 |            |
| com.merlab.stackflow.statistics                  |                 |            |
| com.merlab.stackflow.test                        |                 |            |
| com.merlab.stackflow.util                        |                 |            |
