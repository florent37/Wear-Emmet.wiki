##1. Create the protocol module

Create a new library module, for example **wearprotocol**

In the module wearprotocol and import **emmet**

##2. Import Emmet

[![Download](https://api.bintray.com/packages/florent37/maven/Emmet/images/download.svg)](https://bintray.com/florent37/maven/Emmet/_latestVersion)
```java
dependencies {
    import ("com.github.florent37:emmet:1.0.0@aar"){
        transitive=true
    }
}
```

##3. Write the protocol

Declare your protocol into an interface
```java
public interface WearProtocol{
    public void sayHello();

    public void sayGoodbye(int delay, String text, MyObject myObject);
}
```

##4. Add the shared models

Create your shared models into this module
```java
public class MyObject{
    private String name;

    public MyObject(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

![Alt wearprotocol](https://raw.githubusercontent.com/florent37/Emmet/master/mobile/src/main/res/drawable/module_protocol_small.png)

##5. Import this module into Wear/Smartphone modules

Then import **wearprotocol** into your watch & smartphone modules

```java
dependencies {
    compile project(':wearprotocol')
}
```