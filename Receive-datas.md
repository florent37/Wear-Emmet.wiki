To receive datas, simply register a Receiver (can be used from Wear or Smartphone)
```java
emmet.registerReceiver(WearProtocol.class,new WearProtocol() {
    @Override
    public void sayHello() {
        Log.d(TAG,"sayHello");
    }

    @Override
    public void sayGoodbye(int delay, String text, MyObject myObject) {
        Log.d(TAG,"sayGoodbye "+delay+" "+text+" "+myObject.getName());
    }
});
```

Or directly implement it
```java
public class **** implements WearProtocol {

    @Override
    public void onCreate() {
        super.onCreate();
        getEmmet().registerReceiver(WearProtocol.class,this);
    }

    @Override
    public void sayHello() {
        Log.d(TAG,"sayHello");
    }

    @Override
    public void sayGoodbye(int delay, String text, MyObject myObject) {
        Log.d(TAG,"sayGoodbye "+delay+" "+text+" "+myObject.getName());
    }
}
```