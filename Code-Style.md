# GENERAL

1.  Do not use hardcoded strings. Use values/strings.xml to store string resources. 

### don't
```diff
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        - android:text="Hello World"/>
```