# Web API

| Path          | description     |
|---------------|-----------------|
| GET /webs     | get list of web |
| GET /webs/:id | get a web       |
| POST /webs    | create web      |

# Paramaters

| field       | type | DB place | description               |
|-------------|------|----------|---------------------------|
| task_id     | int  | web      | task_id                   |
| url         | str  | web      | url                       |
| hashed_url  | str  | web      | hashed url                |
| http_status | int  | web      | http status code          |
| title       | str  | web      | the title of the web page |
| host        | str  | web      | the host of web page      |
| kind        | str  | web      | type of web page          |

# Example
