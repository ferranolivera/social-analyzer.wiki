## Get Settings
To get the current settings, you need to use this route `/get_settings`. This route will respond with a dictionary object that has `proxy:target http or https proxy`, `user_agent:custom user agent`, `google:[google api key,google api cv]` and `websites:[{website entry},{website entry},{website entry}..]`

```bash
curl -X GET http://0.0.0.0:9005/get_settings

{
   "proxy":"http://1.2.3.4:8080",
   "user_agent":"Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:84.0) Gecko/20100101 Firefox/84.0",
   "google":[
      "******",
      "******"
   ],
   "websites":[
      {
         "index":0,
         "url":"example.ccc",
         "selected":"false"
      }
   ]
}
```
Each website entry has `"index": an index`, `"url":"example.ccc"` and `"selected":"where is active or not (true or false)"`

```bash
   "websites":[
      {
         "index":0,
         "url":"example1.ccc",
         "selected":"false"
      },
      {
         "index":0,
         "url":"example2.ccc",
         "selected":"true"
      },
      {
         "index":0,
         "url":"example3.ccc",
         "selected":"false"
      }
   ]
```

## Save Settings
To save the current settings, you need to use this route `/save_settings`. It needs the following parameters `websites=indexes separated by comma`, `user_agent=custom user agent`, `proxy=target http or https proxy`, `google_key=google api key` & `google_cv=google cv key`

```bash
curl -X POST http://0.0.0.0:9005/save_settings -d "websites=1,2&user_agent=Mozilla&proxy=&google_key=******&google_cv=******" 
```