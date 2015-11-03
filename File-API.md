# File API

| Path          | description     |
|---------------|-----------------|
| GET /files     | get list of file |
| GET /files/:id | get a file       |
| POST /files    | create file      |


# Parameters

| field   | type | DB place | description          |
|---------|------|----------|----------------------|
| id      | int  | file     | id                   |
| task_id | int  | file     | task id              |
| web_id  | int  | file     | web id               |
| name    | str  | file     | name of file         |
| kind    | str  | file     | type of file         |
| uri     | str  | fiel     | ss uri for this file |

# Example