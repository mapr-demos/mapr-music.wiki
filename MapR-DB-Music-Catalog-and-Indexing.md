
Create Indices for the demontration:

```
$ maprcli table index add -path /apps/albums -index idx_language -indexedfields '"language":1'

$ maprcli table index add -path /apps/albums -index idx_name_date -indexedfields '"name":1,"released_date":1' -includedfields '"artists"'


```
