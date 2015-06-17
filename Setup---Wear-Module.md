To use Emmet, you have to create an new instance for each activity and attach it to his life-cycle

```java
public class MainActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Emmet.onCreate(this);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Emmet.onDestroy();
    }
}
```