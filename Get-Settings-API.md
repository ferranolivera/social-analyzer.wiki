```bash
[ Backend route (Post Request) ]

http://0.0.0.0:9005/get_settings
```

```bash
[ Example ]

curl -X GET http://0.0.0.0:9005/get_settings

{
  "google": ["******", "******"],
  "detections": [{
    "index": 1,
    "url": "500px.com",
    "selected": "false"
  }
  ...
  ...
  ...
  {
    "index": 298,
    "url": "zhihu.com",
    "selected": "true"
  }]
}
```