# GENERAL

1.  Do not use hardcoded strings. Use values/strings.xml to store string resources. 

```diff 
+ do
        android:text="@string/hello_world"
        textView.setText(R.string.great);

- don't
        android:text="Hello World"
        textView.setText("So bad!");
```

2. Do not use hardcoded values for text size, margins, paddings, etc.