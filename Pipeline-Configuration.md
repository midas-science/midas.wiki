In midas, a pipeline configuration is a JSON file containing the name of the pipeline, a source, an optional target and an array of enrichers.

```json
    {
       "name":"PIPELINE_NAME",
       "source":{
          "json":{
             "path":"ABSOLUTE_PATH_TO_SOURCE_FILE/transactions.json"
          }
       },
       "target":{
          "json":{
             "path":"ABSOLUTE_PATH_TO_TARGET_FILE/transactions.json"
          }
       },
       "enrichers":[
          {
             "name":"NAME_OF_YOUR_ENRICHER",
             "path":"ABSOLUTE_PATH_TO_YOUR_ENRICHER",
             "config":{
                "input_parameter":"JSON_PATH_EXPRESSION",
                "target_property":"TARGET_PROPERTY_NAME"
             }
          }
       ]
    }
```

**Name**

The name of the enrichment pipeline. This can be anything descriptive.

```json
    "name": "PIPELINE_NAME"
```

# **Source**

The source specifies the file that you want to enrich. Currently, midas supports CSV, JSON and XSLX files.

**JSON**

```json
    "source": { "json": { "path": "ABSOLUTE_PATH_TO_SOURCE_FILE.json" } }
```

**CSV**

```json
    "source": { "csv": { "path": "ABSOLUTE_PATH_TO_SOURCE_FILE.csv" } }
```

**XLSX**

```json
    "source": { "xlsx": { "path": "ABSOLUTE_PATH_TO_SOURCE_FILE.xlsx" } }
```

# **Target (optional)**

The target is useful if you want to convert your source file into another format. If no target is specified, the target will be equal to the source. The notation is exactly the same as for the source.

**JSON**

```json
    "target": { "json": { "path": "ABSOLUTE_PATH_TO_TARGET_FILE.json" } }
```

**CSV**

```json
    "target": { "csv": { "path": "ABSOLUTE_PATH_TO_TARGET_FILE.json" } }
```

**XLSX**

```json
    "target": { "xlsx": { "path": "ABSOLUTE_PATH_TO_TARGET_FILE.xlsx" } }
```

# **Enrichers**

Enrichers are JavaScript classes that are responsible for sending data to an external data source, transforming it and and passing it back to the midas core.

```json
    "enrichers":[
       {
          "name":"NAME_OF_YOUR_ENRICHER",
          "path":"ABSOLUTE_PATH_TO_YOUR_ENRICHER",
          "config":{
             "input_parameter":"JSON_PATH_EXPRESSION",
             "target_property":"TARGET_PROPERTY_NAME"
          }
       }
    ]
```

Each enricher requires a name (must be equal to it's filename), a path to it and a configuration that specifies the input parameter from the source and the property name of the target.

## **Throttling and API rate limits**

Most APIs will implement some kind of rate limits, i.e. you are only allowed to make a certain number of requests within a specific time window. midas allows you to configure these limits in a straightforward way and it handles it automatically. Therefore, a special `rate_limit` property can be added to the enrichment configuration.

Basically, `rate_limit` is an object with the two following properties:

    | Property           | Possible values                                                  |
    |--------------------|------------------------------------------------------------------|
    | number_of_requests | <ul><li>-1 : Unlimited</li><li>N : Number of requests</li></ul>  |
    | time_window        | <ul><li>s : Second</li><li>m : Minute</li><li>h : Hour</li></ul> |

In the example below, midas will make a maximum of 100 requests per minute.

```json
    "enrichers":[
       {
          "name":"NAME_OF_YOUR_ENRICHER",
          "path":"ABSOLUTE_PATH_TO_YOUR_ENRICHER",
          "config":{
             "input_parameter":"JSON_PATH_EXPRESSION",
             "target_property":"TARGET_PROPERTY_NAME",
             "rate_limit":{
                "number_of_requests":"100",
                "time_window":"m"
             }
          }
       }
    ]
```

## **Additional Configuration (API Keys etc.)**

Often, APIs require keys to authenticate and authorize requests. The config property of the enricher definition can be used to pass such data. For example:

```json
    "enrichers":[
       {
          "name":"NAME_OF_YOUR_ENRICHER",
          "path":"ABSOLUTE_PATH_TO_YOUR_ENRICHER",
          "config":{
             "input_parameter":"JSON_PATH_EXPRESSION",
             "target_property":"TARGET_PROPERTY_NAME",
             "api_key":"MY_API_KEY"
          }
       }
    ]
```

## **Chaining**

It is possible to chain multiple enrichers by passing them in an array.

```json
    "enrichers":[
       {
          "name":"NAME_OF_YOUR_ENRICHER_1",
          "path":"ABSOLUTE_PATH_TO_YOUR_ENRICHER",
          "config":{
             "input_parameter":"JSON_PATH_EXPRESSION",
             "target_property":"TARGET_PROPERTY_NAME",
             "api_key":"MY_API_KEY"
          }
       },
       {
          "name":"NAME_OF_YOUR_ENRICHER_2",
          "path":"ABSOLUTE_PATH_TO_YOUR_ENRICHER",
          "config":{
             "input_parameter":"JSON_PATH_EXPRESSION",
             "target_property":"TARGET_PROPERTY_NAME",
             "api_key":"MY_API_KEY"
          }
       }
    ]
```