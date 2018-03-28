A **midas** enricher is just a JavaScript class which is responsible for taking the input data from the source file, sending it to an external data source and returning the result as a Promise. 

By default, each enricher is bundled with [*request-promise*](https://github.com/request/request-promise) to easily make asynchronous HTTP calls. However, you can use any other library that you want. 

The following code skeleton shows how such an enricher class is structured:

```javascript
    class Enricher {
      constructor(rp, inputData, config) {}
      getConfig() {}
      getName() {}
      setData(inputData) {}
      process(inputData) {}
    };
```

#### Calling an API

The main method in each enricher is `process()`. This method is responsible for sending the data to the API endpoint and to process and transform the response. The input parameter of `process()` , i.e. `input_data` , is the data point that was defined via [JSON Path](http://goessner.net/articles/JsonPath/) in the configuration. It is mandatory that `process()`returns a promise.

**Let's see an example:**

The following `process()`method will send `input_data`to the ipapi.co API and return the response as a Promise. 

```javascript
    process(input_data) {
    
            /* ipapi REST API 
            https://ipapi.co/api/
            Endpoint
            GET https://ipapi.co/{ip}/{format}/
         
            */
    
            let req_url = 'https://ipapi.co/' + input_data +'/json/';
            let options = {
                uri: req_url,
                headers: {
                    'User-Agent': 'midas'
                },
                json: true // Automatically parses the JSON string in the response
            };
    
            return this.rp(options).then((result) => {
                let _result = [];
    
                try {
                    delete result.ip;
                    _result = result;
                } catch (e) {
                    _result = null
                }
    
                return Promise.resolve(_result);
            }).catch((err) => {
    
                return Promise.resolve('ERROR HAPPENED');
            });
    
        }
```
 

#### Configuration

Some APIs may require an authentication before you can use them. Usually, it's not a good practice to include authentication information into the enricher directly. A better approach is to make use of the `config`option in the pipeline configuration.

For example:

```json
    {
    			"name": "Ipapi",
    			"path": "ABSOLUTE_PATH_TO_YOUR_ENRICHER",
    			"config": {
    				"input_parameter": "$.*.ip_address",
    				"target_property": "ip_location",
    				"access_token" : "my_access_token"
    			}
    		}
```

Basically, you can define whatever you want in the configuration object. Within the enricher class, the configuration can be accessed via `this.getConfig()`.

#### Examples

The following code skeleton can be used as a starting point to create a new enricher:

```javascript
    "use strict";
    var Enricher = class Enricher {
    
      constructor(rp, inputData, config) {
        //npm request-promise is used for handling requests
        //see: https://github.com/request/request-promise
        this.rp = rp;
        //loads inputData of the target file specified in the source object path in your config
        this.inputData = inputData;
        //loads config for this enrichment
        this.config = config;
      }
    
      getConfig() {
        return this.config;
      }
    
      getName() {
        return 'Enricher';
      }
    
      setData(inputData) {
        this.inputData = inputData;
      }
    
      process(inputData) {
        // Do stuff here
        return Promise.resolve(inputData);    
      }
    };
    
    module.exports.Enricher = Enricher;
```

You can find various pre-made enrichers in the official midas repository.

#### Rate limiting

Don't bother, midas will take care of it! The only thing you have to do is to define the actual rates in your pipeline configuration:

 
```json
    			"name": "Ipapi",
    			"path": "ABSOLUTE_PATH_TO_YOUR_ENRICHER",
    			"config": {
    				"input_parameter": "$.*.ip_address",
    				"target_property": "ip_location",
    				"rate_limit": {
    					"number_of_requests": 10,
    					"time_window": "s"
    				}
    			}
```

Read the [pipeline configuration](https://github.com/midas-science/midas/wiki/Pipeline-Configuration) guide for more information about rate limiting.