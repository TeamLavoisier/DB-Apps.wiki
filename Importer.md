The Importer is one of the biggest components of the Core package. Its purpose is primarily to import different kind of formatted data into a said database.

The resource is located in the **/importer/** entry.

In order to import data use

POST **/importer/{database}/{dataType}**

The data (JSON, XML, Binary...) should be send as a POST header as a parameter named **data**

For instance, in order to import JSON data into MySQL database, you should contact

POST **/importer/mysql/json**

**data:** {"Entity": [{"col1": "val1", "col2": "val2"}, {"col1": "val11", "col2": "val12" ]}

### Constraints
- Each main key in **data** should be a valid entity name e.g. **Sale, Vendor**, etc...
- Each inner key in the array should be a valid column for that entity. 
- AutoIncrement columns should be excluded as inner keys

### Example for contacting the API with JavaScript and importing 2 vendors with JSON

    var xmlhttp = new XMLHttpRequest();
    var data = {};
    data.vendor = [];
    data.vendor.push({"name": "Kamenitza"});
    data.vendor.push({"name": "Becks"});
    /**
    {
        "vendor": [
            {
                "name": "Kamenitza"
            },
            {
                "name": "Becks"
            }
        ]
    }
    */
    var params = "data=" + JSON.stringify(data);
    xmlhttp.open("POST","http://localhost:8004/DBAppsProject/importer/mysql/json", true);
    xmlhttp.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
    xmlhttp.setRequestHeader("Content-length", params.length);
    xmlhttp.setRequestHeader("Connection", "close");

    xmlhttp.send(params);

