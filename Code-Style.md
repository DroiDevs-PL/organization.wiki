# GENERAL

1.  Do not use hardcoded strings. Use values/strings.xml to store string resources. 

```diff 
- don't
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World"/>

+ do
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/hello_world"/>

```

