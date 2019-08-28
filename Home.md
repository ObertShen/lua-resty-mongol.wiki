Welcome to the lua-resty-mongol wiki!

Next Plan:

+ enbale cursor sort and skip

+ fix find method bug !!!

```
col:find({}, {_id=0}, 0)

will return less records than all records.
```