In `ColorsActivity.java` create Adapter for color list.
<br>The first parameter is used to pass `the context` means the reference of current class.
<br>The second parameter is `resource id` used to set the layout(xml file) for list items in which you have a text view.
<br>The third parameter is `textViewResourceId` which is used to set the id of TextView where you want to display the actual text.
```java
        // Create list of colors
        ArrayList<String> colors = new ArrayList<>();
        colors.add("red");
        colors.add("green");
        colors.add("gray");
        colors.add("black");

        // Create Adapter for this color list.
        ArrayAdapter<String> adapter =
                new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, colors);

        // Set this adapter for GridView
        GridView view = findViewById(R.id.rootColors);
        view.setAdapter(adapter);
```

Change LinearLayout to GridView in activity_colors.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<GridView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/rootColors"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:numColumns="3"
    android:stretchMode="columnWidth"
    android:gravity="center"
    tools:context=".ColorsActivity">

</GridView>
```