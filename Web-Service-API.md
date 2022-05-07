## Common Components and many endpoints
Accept content: JSON file    
Request header: /api/anime/{request}  
Request parameter: request, specific information  

status code:   
200 Success  
400 Missing data  
404 Page not found   
405 Request not support  
409 Request have conflict with data   
415 Request reject because unsupported format of data

## HTTP methods
 - GET /api/anime/ -> Return all data 
 - POST /api/anime/add/{data} -> Add new data
 - PUT /api/anime/edit/{data} -> Edit data
 - DELETE /api/anime/delete/{data} -> Delete data.

## Example
- GET /api/anime/    
respond:
   ```json
   {
    "success": "true",
    "data": [
        {
            "AnimeID": 1,
            "Name": "Fairy Tail",
            "StudioID": 1,
            "Episodes": 328,
        },
        {
            "AnimeID": 2,
            "Name": "Anohana",
            "StudioID": 1,
            "Episodes": 11,
        },
        ...
     ]
   }
   ```

 - PUT /api/anime/edit/     
request: 
    ```json
    {
       "AnimeID": 1,
       "Name": "Fairy Tail",
       "StudioID": 1,
       "Episodes": 23
    }
    ```
respond:   
```json
{
    "success": "true",
    "edit_data": [
        {
            "AnimeID": 1,
            "Name": "Fairy Tail",
            "StudioID": 1,
            "Episodes": 23
        }
    ]
}
```
 
    

- POST /api/anime/add/  
request:
```json
 {
    "Name": "Boku no pico",
    "StudioID": 23,
    "Episodes": 5
}
```
respond:
```json
{
    "success": "true",
    "add_data": [
        {
            "AnimeID" : 51,
            "Name": "Boku no pico",
            "StudioID": 23,
            "Episodes": 5
        }
    ]
}
```
- DELETE /api/anime/delete/   
request:    
```json
 {
       "AnimeID": 1,
 }
```
respond:
```json
{
    "success": "true",
    "delete_data": [
        {
            "AnimeID": 1,
            "Name": "Fairy Tail",
            "StudioID": 1,
            "Episodes": 328
        }
    ]
}
```

    
