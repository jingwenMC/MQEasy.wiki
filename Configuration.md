Compatable: 1.1.x-x
***
```yaml
#MQEasy Config File

#Identify the config version
version: 1a

#Built-in ActiveMQ Broker settings
broker:
  enable: false
  ipport: 127.0.0.1:61616

#Remote ActiveMQ Broker's settiings, will not work if "broker.enable" is set to "true"
remote:
  ipport: 127.0.0.1:61616

#The server's ID, will not work in BungeeCord (BungeeCord's server ID is always "bungee")
#The ID will be used in other plugins
id: server1

#Enable debug mode
debug: false
```
***