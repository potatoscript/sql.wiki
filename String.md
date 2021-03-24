# String

* [split_part](#split_part)
* [substring](#substring)

# split_part
```sql
  //fieldText = RT2027-B0YX
  split_part(fieldText, '-',1) // output => RT2027
  split_part(fieldText, '-',2) // output => B0YX
```

[home](#String)
# substring
```sql
   //fieldText = RT2027-B0YX
   substring(fieldText 1 for 2) // output => RT
   substring(split_part(fieldText,'-',2) from 1 for 1) // output => B
```





