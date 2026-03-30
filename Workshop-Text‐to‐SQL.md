# Workshop :: Text-to-SQL
* [Main workshop with Python and SQLite](https://github.com/up1/workshop-ai-with-technical-team/tree/main/workshop/demo-sql)
* [Vibe coding](https://github.com/up1/demo-text-to-sql)
  * Python and [Flask](https://flask.palletsprojects.com/en/stable/)
  * SQLite

## Workshop with Full Stack development
* Frontend
  * Design UI and Design system
  * ReactJS
  * Call REST API with fetch ot axios library
* Backend
  * REST API with NodeJS
  * Database = SQLite

## UI Design
* Design to Code
* Code to Design

### Tools
  * [Figma MCP](https://www.figma.com/mcp-catalog/)
  * [Pencil MCP](https://docs.pencil.dev/getting-started/ai-integration)

### Create project with [Vite](https://vite.dev/guide/)
```
$npm create vite@latest
```

## REST API Design

### API Design
* [Swagger or OpenAPI](https://swagger.io/)

```
POST /api/report
HTTP Request body
{
  "question": "<input>"
}

HTTP Response with JSON format
code=200 with dynamic column_name and value
{
    "results"[
        "column_name_1": "value1",
        "column_name_2": "value2",
        "column_name_3": "value3",
    ],
    "page_no": 1,
    "size": 10
}

code=404 with data not found
{
   "message": "Data not found"
}

code=500
{
   "message": "System error"
}
```

### Database design
```
CREATE TABLE IF NOT EXISTS employees (
        id INTEGER PRIMARY KEY,
        name TEXT,
        department TEXT,
        salary INTEGER)
```




