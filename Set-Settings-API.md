```bash
[ Backend route (Post Request) ]

http://0.0.0.0:9005/save_settings
```

```bash
[ Input Parameters ]

detections <- a buffer of websites to turn on (indexes from get_settings)
google_key <- google api key
google_cv  <- google api cv
```

```bash
[ Example ]

curl -X POST http://0.0.0.0:9005/save_settings -d "detections=1,2,3,4,5&google_key=******&google_cv=******" 

"Done"
```