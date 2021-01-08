To save the current settings, you need to use this route `/save_settings`. It needs the following parameters `websites=indexes separated by comma`, `user_agent=custom user agent`, `proxy=target http or https proxy`, `google_key=google api key` & `google_cv=google cv key`

```bash
curl -X POST http://0.0.0.0:9005/save_settings -d "websites=1,2&user_agent=Mozilla&proxy=&google_key=******&google_cv=******" 
```