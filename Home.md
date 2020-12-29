Welcome to the social-analyzer wiki!

This project contains API and Web App for analyzing & finding a person profile across 300+ social media websites. It includes different string analysis and detection modules, you can choose which combination of modules to use during the investigation. The detection modules utilize a rating mechanism based on different detection techniques, which produces a rate value that starts from 0 to 100 (No-Maybe-Yes)


***
Try me!

```bash
curl -X GET http://0.0.0.0:9005/get_settings
curl -X POST http://0.0.0.0:9005/save_settings -d "detections=1,2,3,4,5&google_key=******&google_cv=******" 
curl -X POST http://0.0.0.0:9005/url -d "string=joe&option=WordInfo&uuid=12345678"
```