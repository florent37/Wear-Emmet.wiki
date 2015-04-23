To use Emmet on WearableListenerService, you have two options

##1. Extend EmmetWearableListenerService
```java
public class WearService extends EmmetWearableListenerService implements WearProtocol {

    @Override
    public void onCreate() {
        super.onCreate();

        Emmet emmet = getEmmet();
    }

}
```

##2. Add Emmet to your Service

```java
public class WearServiceCustom extends WearableListenerService {

    private Emmet emmet = new Emmet();

    @Override
    public void onCreate() {
        super.onCreate();
        emmet.onCreate(this);
    }

    @Override
    public void onDestroy() {
        super.onDestroy();
        emmet.onDestroy();
    }

    @Override
    public void onMessageReceived(MessageEvent messageEvent) {
        super.onMessageReceived(messageEvent);
        //on WearableListenerService you have to dispatch onMessageReceived(x)
        emmet.onMessageReceived(messageEvent);
    }

    @Override
    public void onDataChanged(DataEventBuffer dataEvents) {
        super.onDataChanged(dataEvents);
        //on WearableListenerService you have to dispatch onDataChanged(x)
        emmet.onDataChanged(dataEvents);
    }
}
```