To send datas, just create a Sender (can be used from Wear or Smartphone)

```java
WearProtocol wearProtocol = emmet.createSender(WearProtocol.class);
```

And simply call method on the implemented protocol

```java
wearProtocol.sayHello();
```

Can be used with parameters
```java
wearProtocol.sayGoodbye(3,"bye", new MyObject("DeLorean"));
```