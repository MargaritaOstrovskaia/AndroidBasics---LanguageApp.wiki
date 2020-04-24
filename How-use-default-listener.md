In your Activity set listener on the View:
```java
        TextView textViewColors = findViewById(R.id.colors);
        textViewColors.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // start new Activity
                startActivity(new Intent(view.getContext(), ColorsActivity.class));
            }
        });
```