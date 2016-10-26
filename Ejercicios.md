##1. Operaciones Básicas

###1.1. Puesta en marcha del sistema
- Inicio de Zookeeper (editar configuración en `config/zookeeper.properties` y luego iniciar con `bin/zookeeper-server-start.sh config/zookeeper.properties`)
- Inicio de Broker Kafka (editar configuración en `config/server.properties` y luego iniciar con `bin/kafka-server-start.sh config/server.properties`)

###1.2. Producir y consumir mensajes
- Crear tópico X (usar `kafka-topics.sh` con la opción `--create`)
- Producir mensajes a X (usar `kafka-console-producer.sh`)
- Consumir mensajes desde X (usar `kafka-console-consumer.sh`)
- Consumir desde el comienzo de X (`--from-beginning`)

- Producir mensajes a tópico Y (sin crearlo anteriormente) ¿Qué ocurre?
- Inspeccionar tópicos (usar `kafka-topics.sh` con la opción `--describe` o `--list`)
- Configurar `auto.create.topics.enable=false` en las propiedades del broker
- Producir mensajes a tópico Z (sin crearlo anteriormente). ¿Qué ocurre?

###1.3. Replicación de tópicos
- Crear topico replicado (`--replication-factor` > 1)
- Inspeccionar liderazgo
- Bajar al lider (`kill -9 <process number>`)
- Re-inspeccionar liderazgo

##2. Administración

###2.1 Eliminación de tópicos
- Borrar tópicos (usar `kafka-topics.sh` con la opción `--delete`)
- Inspeccionar tópicos
- Borrado manual (borrar en zookeeper usando `zookeeper-shell.sh`, y luego borrar los directorios donde se guardaban los logs de zookeeper y kafka para dicho topico)
- Configuración para permitir borrado automático (`delete.topic.enable=true`)
- Crear y borrar tópico, y ver qué pasa.

###2.2 Políticas de retención
- Configurar log.retention.bytes=1024, producir mensajes e inspeccionar log
- Configurar log.retention.minutes=3, producir mensajes y consumir 

###2.3 Balanceo del liderazgo
- Crear 5 brokers (tmux)
- Crear 2 tópicos, con 10 particiones c/u, factor de replicación 4. 
- Inspeccionar el liderazgo
- Bajar un broker e Inspeccionar el liderazgo
- Levantar el broker bajado e inspeccionar el liderazgo
- Ejecutar `kafka-preferred-replica-election.sh` e inspeccionar el liderazgo ¿Qué conclusiones pueden sacar?
- Repetir el ejercicio configurando 'auto.leader.rebalance.enable' en la configuración del broker.

###2.4 Modificación de tópicos
- como definir propiedades por tópico. 
-modificarlas
- como eliminarlas. 

###2.5 Modificar cluster
- Aumento de particiones 

###2.6 Monitoreo

alt 0. Checking consumer position

alt 1. Kafka Manager.

`git clone https://github.com/yahoo/kafka-manager.git`
`git fetch origin pull/282/head:0.10.0`
`git checkout 0.10.0`


alt 2. Kafka Offset Monitor.
https://quantifind.com/KafkaOffsetMonitor/


##3. API de Productor
- Ejecutar productor fire-and-forget y `kakfa-console-consumer.sh`
- Ejecutar con broker abajo
- Repetir prueba con productor síncrono.
- Repetir prueba con configración de acks=0 y acks=all
- Ejecutar productor con multiples particiones (tmux)
- Prueba con skew de datos
- Prueba con serialización

##4. API de Consumidor
- Ejecutar consumidor automatico
- Configurar `enable.auto.commit=false` y ejecutar consumidor con `commitSync()`
- Repetir prueba con `commitAsync( callback() )`
- Crear grupos de consumidores en threads
- Prueba con deserialización

