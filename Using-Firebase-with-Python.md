We currently use **pyrebase** library.
```python
firebase = pyrebase.initialize_app(config) # **CONFIG WILL BE EXPLAINED LATER**
db = firebase.database()
```

1) Creating path root->'level1'->'level2' without adding data:
```python
db.child('level1').child('level2')
```

2) Getting all keys on the path root->'level1'->'level2':
```python
ans = db.child('level1').child('level2').shallow().get().val() # <class 'dict_keys'> 
```

3) Getting key of some data entry
3.1) 
Code:
```python
db.child('level1').remove()
db.child('level1').child('level2').push({'a': 1, 'b': 2})
db.child('level1').child('level2').push({'a': 3, 'b': 5})
db.child('level1').child('level2').push({'a': 2, 'b': 0})
ans = db.child('level1').get()
print(ans.key())
print(ans.val())
ans = db.child('level1').child('level2').get()
print(ans.key())
print(ans.val())
ans = db.child('level1').child('level2').shallow().get()
print(ans.key())
print(ans.val())
```

Response:
```python
level1
OrderedDict([('level2', {'-LB0rqYKt__lM3UHdFLq': {'a': 1, 'b': 2}, '-LB0rqpS3c63IJS6G8St': {'a': 3, 'b': 5}, '-LB0rqyqateehFDmSkt9': {'a': 2, 'b': 0}})])
level2
OrderedDict([('-LB0rqYKt__lM3UHdFLq', {'a': 1, 'b': 2}), ('-LB0rqpS3c63IJS6G8St', {'a': 3, 'b': 5}), ('-LB0rqyqateehFDmSkt9', {'a': 2, 'b': 0})])
level2
dict_keys(['-LB0rqYKt__lM3UHdFLq', '-LB0rqpS3c63IJS6G8St', '-LB0rqyqateehFDmSkt9'])
```