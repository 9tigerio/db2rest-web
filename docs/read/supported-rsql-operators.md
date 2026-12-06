---
sidebar_position: 3
---

# Supported RSQL Operators


DB2Rest supports the following RSQL operators. 


| Operator       | Description             |
|----------------|-------------------------|
| ==             | equal                   | 
| !=             | not equal               | 
| >              | greater than            | 
| =gt=           | greater than            | 
| >=             | greater than or equal   | 
| =ge=           | greater than or equal   |
| \<             | less than               | 
| =lt=           | less than               | 
| \<=            | less than or equal      | 
| =le=           | less than or equal      | 
| =in=           | in                      | 
| =out=          | not in                  | 
| =like=         | like                    | 
| =ilike=        | case-insensitive like   |
| =notlike=      | not like                |
| =nk=           | not like                |
| =notilike=     | case-insensitive not like |
| =nik=          | case-insensitive not like |
| =startWith=    | start with ex - Joy%    | 
| =endWith=      | end with ex - %Ful      | 
| =isnull=       | is null                 | 
| =null=         | is null                 | 
| =na=           | is null                 | 
| =isnotnull=    | is not null             | 
| =notnull=      | is not null             | 
| =nn=           | is not null             | 
| =jsonbContain= | JSONB Contain           |
| =jbc=          | JSONB Contain           |
| =jsonbContain= | JSONB Contain           |
| =jbe=          | JSONB Equal             |
| =jbKeyExist=   | JSONB Key Exists        |
| =jcInArray=    | JSON Contained in Array |

## Wildcard behavior for `like` / `ilike` operators

The wildcard wrapping behavior for `=like=`, `=ilike=`, `=notlike=` (`=nk=`), and `=notilike=` (`=nik=`) is controlled by the `db2rest.autoWrapLikeWildcards` configuration property (environment variable: `AUTO_WRAP_LIKE_WILDCARDS`):

```yaml
db2rest:
  autoWrapLikeWildcards: true # default
```

- **When `true` (default):** DB2Rest automatically wraps the parameter with `%` as both prefix and suffix (`%value%`), matching rows that contain the value. For example, `title=ilike=academy` matches using `%academy%`.
- **When `false`:** DB2Rest does **not** add any `%` wildcards automatically and passes the parameter value directly to the SQL `LIKE` / `ILIKE` expression. This gives full control over SQL wildcard placement:
  - Prefix match: `title=ilike=acad%`
  - Suffix match: `title=like=%DINOSAUR`
  - Contains match: `title=ilike=%acad%`
  - Pattern match: `title=like=ACAD%DINOSAUR`
  - Exact match (no wildcards): `title=ilike=academy dinosaur`

:::tip

When sending raw HTTP query strings with explicit `%` wildcards, URL-encode `%` as `%25` (for example: `?filter=title=ilike=acad%25`). Most HTTP clients and URL builders handle this automatically when passing query parameters.

:::

 

    
