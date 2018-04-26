We currently use **pyrebase** library.
```python
firebase = pyrebase.initialize_app(config) # **CONFIG WILL BE EXPLAINED LATER**
db = firebase.database()
```

1) Creating path root->'level1'->'level2' without adding data:
