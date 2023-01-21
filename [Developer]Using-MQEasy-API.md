Compatable: 2.0.x
***
It's very easy to integrate your plugin into MQEasy.  
### 1. Add the dependency 
[![](https://jitpack.io/v/jingwenMC/MQEasy.svg)](https://jitpack.io/#jingwenMC/MQEasy)  
Maven:
```xml
<repositories>
    <!--...-->
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```xml
<dependency>
    <groupId>com.github.jingwenMC</groupId>
    <artifactId>MQEasy</artifactId>
    <version>v2.0.1</version>
    <scope>provided</scope>
</dependency>
```
Gradle:
```groovy
repositories {
    //...
    maven { url 'https://jitpack.io' }
}
```
```groovy
dependencies {
    //...
    compileOnly 'com.github.jingwenMC:MQEasy:v2.0.1'
}
```
### 2. Create a listener
```java
public class MQEasyListener extends MQEasyPlugin {
    @Override
    public MQEasyPluginInfo getPluginInfo() {
        //If you are coding on Bukkit, you can just import "top.jingwenmc.mqeasy.api.plugin.BukkitMQEasyPluginInfo"
        //and use "return new BukkitMQEasyPluginInfo(YourPlugin.getInstance());"
        return new MQEasyPluginInfo() {
            @Override
            public String getName() {
                return "Example";
            }

            @Override
            public List<String> getAuthors() {
                List<String> list = new ArrayList<>();
                list.add("Example");
                return list;
            }

            @Override
            public String getVersion() {
                return "Example";
            }

            @Override
            public String getDescription() {
                return "Example";
            }

            @Override
            public String getWebsite() {
                return "www.example.com";
            }
        };
    }

    @Override
    public void onReceiveNoReturn(MessageType messageType, String s, CommonMessage<String> commonMessage) {
        //Your code
    }

    @Override
    public Receipt onReceiveNeedReturn(MessageType messageType, String s, CommonMessage<String> commonMessage) {
        //Your code
    }
}

``` 
### 3. Register the listener
```java
MQEasyPlugin mqEasyListener = new MQEasyListener();

@Override
public void onEnable() {
    //...
    MQEasyApi.registerPlugin(mqEasyListener);
    //...
}

public MQEasyPlugin getMQEasyListener() {
    return mqEasyListener;
}
```
### 4. Using MQEasy API to send message
```java
getMQEasyListener().getApi().sendMessageToServerNoReturn("your_server","Hello, MQEasy!");
//More can be found at: https://jingwenmc.github.io/MQEasy/top/jingwenmc/mqeasy/api/MQEasyApi.html
```
If you have any question, feel free to open an issue, or contact me by email: `jingwenmc@foxmail.com`.
***
Further Reading:  
MQEasy Javadoc: https://jingwenmc.github.io/MQEasy/