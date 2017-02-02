# Hsoub IO
***
Functions

*initializing*
```javascript
  const Hsoub = require("hsoub");
  var IO = new Hsoub.io("email","password");
```

**Get** Profile
```javascript 
IO.profile(<user>,<search>, <callback>)
```
- `user` User Id Like `xlmnxp`
- `search` search in `'comments'` for user comments, `'communites'` for user communites, `'favorites'` for user favorites , `null` for user posts
- `callback` return results in `callback(error,results)`