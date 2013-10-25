* iron.json layouts
  * [Basic](iron_dot_json#basic-ironjson-file)
  * [Product Specific Overrides](iron_dot_json#ironjson-file-with-product-override)
  * [Storing Multiple Environments in one file](iron_dot_json#ironjson-file-with-environment-names)

### Basic iron.json file
```json
{
  "project_id": "PROJECT ID HERE",
  "token": "YOUR TOKEN HERE"
}
```

### iron.json file with product override
```json
{
  "project_id": "GLOBAL PROJECT ID",
  "iron_cache": {
    "project_id": "IRONCACHE ONLY PROJECT ID"
  }
}
```

### iron.json file with environment names 
```json
{
  "production": {
    "token": "AAAAAAAAAAAAAAAAAAAAAAAAAAA",
    "project_id": "000000000000000000000001"
  },
  "staging": {
    "token": "BBBBBBBBBBBBBBBBBBBBBBBBBB",
    "project_id": "000000000000000000000002"
  },
  "development": {
    "token": "CCCCCCCCCCCCCCCCCCCCCCCCCC",
    "project_id": "000000000000000000000003"
  },
  "test": {
    "token": "DDDDDDDDDDDDDDDDDDDDDDDDDD",
    "project_id": "000000000000000000000004"
  }
}
```