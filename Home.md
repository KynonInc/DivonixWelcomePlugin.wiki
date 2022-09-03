more info on the .fields in wpconfig.yml _(do your own research on what embed fields are and how they work)_. You can define embed field titles, contents and the boolean by writing text separated by |~|, for example:
```
join.fields:
  - "this is embed title|~|this is embed content|~|true"
  - "you can add more fields|~|like this|~|false"
```