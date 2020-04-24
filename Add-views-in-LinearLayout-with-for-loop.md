Create activity `ColorsActivity`.

Change resource layout `activity_colors.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/rootColors"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".ColorsActivity">

</LinearLayout>
```
In activity add code
```java
        ArrayList<String> colors = new ArrayList<>();
        colors.add("Red");
        colors.add("Green");

        LinearLayout root = findViewById(R.id.rootColors);
        for (int i = 0; i < colors.size(); i++) {
            TextView textView = new TextView(root.getContext());
            textView.setText(colors.get(i));
            root.addView(textView);
        }