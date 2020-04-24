1. Create new activity `ColorsActivity`.
2. In `MainActivity` start `ColorsActivity`:
```java
     Intent intent = new Intent(view.getContext(), ColorsActivity.class);
     startActivity(intent);
```