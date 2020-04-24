Create activity `NumbersActivity`.

Change resource layout `activity_numbers.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/rootNumbers"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".NumbersActivity">

</LinearLayout>
```
In activity add code
```java
        String[] words = new String[10];
        words[0] = "one";
        words[1] = "two";
        // other numbers
        words[9] = "ten";

        LinearLayout root = findViewById(R.id.rootNumbers);
        int count = 0;
        while (count < words.length){
            TextView textView = new TextView(root.getContext());
            textView.setText(words[count]);
            root.addView(textView);

            count = count + 1;
        }
```