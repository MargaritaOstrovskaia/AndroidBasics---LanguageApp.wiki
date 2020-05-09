1. **Create blank Fragment.**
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
        // add your code here
        return rootView;
    }

    @Override
    public void onStop() {
        super.onStop();
    }
}
```
<br>Fragment resource file:
```xml
<ListView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/root"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:drawSelectorOnTop="true" />
```

2. **Fill your fragments.**
<br>Examples, [ColorsFragment](https://github.com/MargaritaOstrovskaia/AndroidBasics---LanguageApp/blob/master/LanguageApp%20lesson-4/app/src/main/java/com/ostrov/languageapp/ColorsFragment.java), [FamilyFragment](https://github.com/MargaritaOstrovskaia/AndroidBasics---LanguageApp/blob/master/LanguageApp%20lesson-4/app/src/main/java/com/ostrov/languageapp/FamilyFragment.java), [NumbersFragment](https://github.com/MargaritaOstrovskaia/AndroidBasics---LanguageApp/blob/master/LanguageApp%20lesson-4/app/src/main/java/com/ostrov/languageapp/NumbersFragment.java), [PhrasesFragment](https://github.com/MargaritaOstrovskaia/AndroidBasics---LanguageApp/blob/master/LanguageApp%20lesson-4/app/src/main/java/com/ostrov/languageapp/PhrasesFragment.java).

3. **In MainActivity add `ViewPager` & `TabLayout`.**

activity_main.xml
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/tan_background"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <com.google.android.material.tabs.TabLayout
        android:id="@+id/sliding_tabs"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        style="@style/CategoryTab" />

    <androidx.viewpager.widget.ViewPager
        android:id="@+id/view_pager"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</LinearLayout>
```

MainActivity.java
```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Find the view pager that will allow the user to swipe between fragments
        final ViewPager pager = findViewById(R.id.view_pager);

        // Create an adapter that knows which fragment should be shown on each page
        CategoryAdapter adapter = new CategoryAdapter(getSupportFragmentManager(), this);

        // Set the adapter onto the view pager
        pager.setAdapter(adapter);

        // Find the tab layout that shows the tabs
        TabLayout tabLayout = findViewById(R.id.sliding_tabs);

        // Connect the tab layout with the view pager. This will
        // - Update the tab layout when the view pager is swiped
        // - Update the view pager when a tab is selected
        // - Set the tab layout's tab names with the view pager's adapter's titles by calling onPageTitle()
        tabLayout.setupWithViewPager(pager);
    }
}
```

4. **Create custom `FragmentPagerAdapter`.**

CategoryAdapter.java
```java
class CategoryAdapter extends FragmentPagerAdapter {
    private Context mContext;

    CategoryAdapter(@NonNull FragmentManager fm, Context context) {
        super(fm);

        mContext = context;
    }

    @NonNull
    @Override
    public Fragment getItem(int position) {
        switch (position) {
            case 0:
                return new NumbersFragment();
            case 1:
                return new FamilyFragment();
            case 2:
                return new ColorsFragment();
            default:
                return new PhrasesFragment();
        }
    }

    @Override
    public int getCount() {
        return 4;
    }

    @Nullable
    @Override
    public CharSequence getPageTitle(int position) {
        switch (position) {
            case 0:
                return mContext.getString(R.string.category_numbers);
            case 1:
                return mContext.getString(R.string.category_family);
            case 2:
                return mContext.getString(R.string.category_colors);
            default:
                return mContext.getString(R.string.category_phrases);
        }
    }
}
```