### 1. Create blank ColorsFragment & ColorsActivity resource xml set to this Fragment.

Fragment `ColorsFragment.java`:
```java
/**
 * A simple {@link Fragment} subclass.
 */
public class ColorsFragment extends Fragment {

    public ColorsFragment() {
        // Required empty public constructor
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View rootView = inflater.inflate(R.layout.word_list, container, false);
        return rootView;
    }
}
```

ColorsActivity resource `word_list.xml`:
```xml
<ListView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/root"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:drawSelectorOnTop="true" />
```

### 2. Create new resource xml for ColorsActivity.

`activity_category.xml`:
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" />
```

### 4. Modify ColorsActivity to use ColorsFragment.

```java
public class ColorsActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_category);
        getSupportFragmentManager().beginTransaction()
                .replace(R.id.container, new ColorsFragment())
                .commit();
    }
}
```