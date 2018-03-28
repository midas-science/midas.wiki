# **Installation**

Install the midas CLI
```bash
npm install -g midas-core
```

# **Enrich IP Addresses with Geolocations**

This example will use geolocation data from ipapi to enrich a CSV file of IP addresses. ipapi.co is a simple IP address lookup service. 

## Step 1 - Clone the Enricher

Clone the IPApi enricher into a directory of your choice.

```bash
git clone [https://github.com/midas-science/enricher-ipapi](https://github.com/midas-science/enricher-ipapi)
```

## Step 2 - Create a CSV source file with IP addresses

Create a new CSV file in the directory of your choice. Use any text editor and save the following as .csv. 

```bash
    ip_address
    104.16.113.88
    138.188.0.0
    41.176.175.47
```

Or use these commands if you are on a Mac. 

```bash
    touch ip_addresses.csv
    printf "ip_address \n104.16.113.88\n138.188.0.0\n41.176.175.47"
```

## **Step 3 - Configure your Pipeline**

Create a file named config.json in which you copy the following and add the absolute paths to the ip_addresses.csv file you created in the previous step and to the enricher your cloned in step one.

```json
    {
    	"name": "IPEnrichment",
    	"source": {
    		"csv": {
    			"path": "ABSOLUTE_PATH_TO_YOUR_FILE/ip_addresses.csv"
    		}
    	},
    	"enrichers": [
    		{
    			"name": "Ipapi",
    			"path": "ABSOLUTE_PATH_TO_YOUR_ENRICHER",
    			"config": {
    				"input_parameter": "$.*.ip_address",
    				"target_property": "ip_location"
    			}
    		}
    	]
    }
```

This config tells midas that your pipeline called "IPEnrichment" should enrich the source file of type CSV with the ipapi enricher. The input_parameter tells the enricher which column of the CSV should be used for the API request to ipapi.co. You need to define the `input_parameter` as [JSON Path](http://goessner.net/articles/JsonPath/). target_property defines how the newly created column is called. For this example it's not relevant, because it will be overwritten when using CSV. 

## **Step 4 - Run your Pipeline**

To run your pipeline use the following command. Replace the path to your config.

```bash
midas enrich -c "PATH_TO_YOUR_CONFIG"
```

That's it. Your file is enriched!

If you want to build your own enricher checkout

[Develop your own Enricher](https://github.com/midas-science/midas/wiki/Develop-your-own-Enricher)