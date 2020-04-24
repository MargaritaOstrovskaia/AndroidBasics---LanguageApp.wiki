In TextView add attribute `onClick`:
```xml
    <TextView
        android:id="@+id/family"
        style="@style/CategoryStyle"
        android:background="@color/category_family"
        android:text="@string/category_family"
        android:onClick="onClickFamily" />
```

Then in your Activity add method `onClickFamily`:
```java
    public void onClickFamily(View view) {
        // start new Activity
        startActivity(new Intent(view.getContext(), FamilyActivity.class));
    }
```