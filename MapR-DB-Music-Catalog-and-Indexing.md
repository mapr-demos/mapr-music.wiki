
Create Indices for the demontration:

```
$ maprcli table index add -path /apps/albums -index idx_language -indexedfields '"language":1'

$ maprcli table index add -path /apps/albums -index idx_name -indexedfields '"name":1'

$ maprcli table index add -path /apps/albums -index idx_released_date -indexedfields '"released_date":-1'


```


List indices of Albums table:

```
$ maprcli table index list -path /apps/albums

```

Delete Indices

```

$ maprcli table index remove -path /apps/albums -index idx_language

$ maprcli table index remove -path /apps/albums -index idx_name

$ maprcli table index remove -path /apps/albums -index idx_released_date

```