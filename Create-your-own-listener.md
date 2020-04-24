Create NumbersClickListener.java class:
```java
public class NumbersClickListener implements View.OnClickListener  {
    @Override
    public void onClick(View view) {
        // start new Activity
        Intent intent = new Intent(view.getContext(), NumbersActivity.class);
        view.getContext().startActivity(intent);
    }
}
```

Use this listener in your Activity:
```java
        NumbersClickListener clickListener = new NumbersClickListener();
        TextView textViewNumbers = findViewById(R.id.numbers);
        textViewNumbers.setOnClickListener(clickListener);
```