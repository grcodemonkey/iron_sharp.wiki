# IRON.JSON

* Read the docs on [iron.io](http://dev.iron.io/mq/reference/configuration/)

* File Layouts
  * [Basic](iron_dot_json#basic-ironjson-file)
  * [Product Specific Overrides](iron_dot_json#ironjson-file-with-product-override)
  * [Storing Multiple Environments in one file](iron_dot_json#ironjson-file-with-environment-names)

* File Locations
  * [.iron.json (Global Config)](iron_dot_json#ironjson)
  * [iron.json (App Config)](iron_dot_json#ironjson-app-settings) 

## File Layouts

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

## File Locations



***
### .iron.json 
***

.iron.json - The Global Config  

Place a file named _.iron.json_ in your home directory (NOTE the leading ".")

**How do I find my home directory?**  

1. _%userprofile%_
1. WIN+R, type ".", hit enter
1. Usually here -> c:\users\{your_user_name}



***
### iron.json app settings
***

Place a file named _iron.json_ in the root of your application.

* For IIS websites this is the site root
  * Be sure to add a **forbidden handler** to your web.config ```<add verb="*" path="iron.json" type="System.Web.HttpForbiddenHandler"/>``` to protect this file from being accessed.
* For any *.exe application, this is the Executing Assembly directory
* Any settings specified here will override any settings specified in the .iron.json file