# GENERAL

1.  Do not use hardcoded strings. Use values/strings.xml to store string resources. 

```diff 
- don't
        android:text="Hello World"

+ do
        android:text="@string/hello_world"
```

