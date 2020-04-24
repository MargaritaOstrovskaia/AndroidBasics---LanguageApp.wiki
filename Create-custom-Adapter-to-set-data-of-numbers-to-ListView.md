### First, create your object class `Word.java`:
```java
/**
 * Contains word and it's translation.
 */
class Word {
    private String mDefaultWord;
    private String mEnglishWord;
    private int mImage;

    /**
     * Create a new Word object.
     * @param defaultWord is the word in the Default language
     * @param englishWord is the word in the English language
     * @param img is image source code
     */
    Word(String defaultWord, String englishWord, int img) {
        this.mDefaultWord = defaultWord;
        this.mEnglishWord = englishWord;
        this.mImage = img;
    }

    String getDefaultWord() { return mDefaultWord; }

    String getEnglishWord() { return mEnglishWord; }

    int getmImage() { return mImage; }
}
```

### Second, create single element of your ListView.
<br>This layout resource file shows data from `Word` class.
<br> Call it `list_item.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp" >

    <ImageView
        android:id="@+id/img"
        android:layout_width="70dp"
        android:layout_height="70dp"
        android:contentDescription="image"
        android:scaleType="fitCenter"
        tools:srcCompat="@android:drawable/sym_def_app_icon" />

    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="70dp"
        android:orientation="vertical"
        android:paddingLeft="16dp"
        android:layout_weight="1" >

        <TextView
            android:id="@+id/default_language_text_view"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:gravity="center_vertical"
            tools:text="lutti" />

        <TextView
            android:id="@+id/english_text_view"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:gravity="center_vertical"
            tools:text="one" />
    </LinearLayout>
</LinearLayout>
```

Your activity layout `activity_numbers.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<ListView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/list"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:paddingBottom="10dp"
    tools:context=".NumbersActivity" />
```

### Third, create custom adapter class 'WordAdapter.java'.
```java
/**
 * {@link WordAdapter} is an {@link ArrayAdapter} that can provide the layout
 * for each list based on a data source, which is a list of {@link Word} objects.
 */
public class WordAdapter extends ArrayAdapter<Word> {
    /**
     * This is our own custom constructor (it doesn't mirror a superclass constructor).
     * The context is used to inflate the layout file, and the list is the data we want
     * to populate into the lists.
     *
     * @param context The current context. Used to inflate the layout file.
     * @param words A List of word objects to display in a list
     */
    public WordAdapter(Context context, ArrayList<Word> words) {
        // Here, we initialize the ArrayAdapter's internal storage for the context and the list.
        // The second argument is used when the ArrayAdapter is populating a single TextView.
        // Because this is a custom adapter for two TextViews and an ImageView,
        // the adapter is not going to use this second argument,
        // so it can be any value. Here, we used 0.
        super(context, 0, words);
    }

    /**
     * Provides a view for an AdapterView (ListView, GridView, etc.)
     *
     * @param position The position in the list of data that should be displayed in the list item view.
     * @param convertView The recycled view to populate.
     * @param parent The parent ViewGroup that is used for inflation.
     * @return The View for the position in the AdapterView.
     */
    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        // Check if the existing view is being reused, otherwise inflate the view.
        View listItemView = convertView;
        if (listItemView == null)
            listItemView = LayoutInflater.from(getContext()).inflate(R.layout.list_item, parent, false);

        // Get the Word object located at this position in the list
        Word w = getItem(position);
        if (w != null) {
            // Find the TextView in the list_item.xml layout with the ID version_name
            // Get the text (default word) from the current Word object
            // Set this text on the defaultWord TextView
            TextView defaultWord = listItemView.findViewById(R.id.default_language_text_view);
            defaultWord.setText(w.getDefaultWord());

            TextView englishWord = listItemView.findViewById(R.id.english_text_view);
            englishWord.setText(w.getEnglishWord());

            ImageView img = listItemView.findViewById(R.id.img);
            img.setImageResource(w.getmImage());
        }

        // Return the whole list item layout (containing 2 TextViews)
        // so that it can be shown in the ListView
        return listItemView;
    }
}
```

### And last, set Adapter to ListView.
```java
        // Create list of words
        ArrayList<Word> words = new ArrayList<>();
        words.add(new Word("один","one", R.drawable.lollipop));
        words.add(new Word("два","two", R.drawable.lollipop));
        words.add(new Word("три","three", R.drawable.lollipop));
        words.add(new Word("четыре","four", R.drawable.lollipop));
        words.add(new Word("пять","five", R.drawable.lollipop));
        words.add(new Word("шесть","six", R.drawable.lollipop));
        words.add(new Word("семь","seven", R.drawable.lollipop));
        words.add(new Word("восемь","eight", R.drawable.lollipop));
        words.add(new Word("девять","nine", R.drawable.lollipop));
        words.add(new Word("десять","ten", R.drawable.lollipop));

        // Create custom Adapter for this word list
        WordAdapter adapter = new WordAdapter(this, words);

        // Set this adapter for ListView
        ListView listView = findViewById(R.id.list);
        listView.setAdapter(adapter);
```