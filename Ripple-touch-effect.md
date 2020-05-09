Add attribute in xml file:
```xml
<item name="android:background">?android:attr/selectableItemBackground</item>
```

### Example:
Add in `styles.xml`
```xml
    <style name="CategoryStyle">
        <item name="android:layout_width">match_parent</item>
        <item name="android:layout_height">@dimen/height</item>
        <item name="android:gravity">center_vertical</item>
        <item name="android:padding">16dp</item>
        <item name="android:textColor">@android:color/black</item>
        <item name="android:textStyle">bold</item>
        <item name="android:textAppearance">?android:textAppearanceMedium</item>
        <item name="android:background">?android:attr/selectableItemBackground</item>
    </style>
```

Add in `activity_main.xml`
```xml

    <FrameLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="@color/category_numbers">
        <TextView
            android:id="@+id/numbers"
            style="@style/CategoryStyle"
            android:text="@string/category_numbers" />
    </FrameLayout>
```