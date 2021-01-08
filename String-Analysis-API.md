To analyze a string or profile, you need to use this route `/url`. This route needs the following parameters `string=string to analyze`, `option=an option to use` & `uuid=some random uuid` 

The current `option[s]` that you can choose from are 

```bash
LookUps                <- Interacts with google api (Needs an API key & CV)
WordInfo               <- Interacts with duckduckgo api
CustomSearch           <- Finds profile by using custom search queries (Needs an API key & CV)
MostCommon             <- Finds all common words in a string, sort them by language
SplitWordsByUpperCase  <- Finds upper case words in a string and splits them
SplitWordsByAlphabet   <- Finds words start with Alphabet letters in a string and splits them
ConvertNumbers         <- Finds numbers in words and convert them into letters
FindNumbers            <- Finds all numbers in a string
FindSymbols            <- Finds all symbols in a string
FindOrigins            <- Finds all sub words and their origins
FindUserProflesFast    <- Finds profiles with get requests based on detection table (fast)
FindUserProflesSlow    <- Finds profiles with webdriver based on detection table (slow)
ShowUserProflesSlow    <- Screenshot profiles with webdriver (slow)
FindUserProflesSpecial <- Finds profiles based on special detection table (slow & limited)
```

Example of analyzing `string=joe` with `option=WordInfo`

```bash

curl -X POST http://0.0.0.0:9005/url -d "string=joe&option=WordInfo&uuid=12345678"

{
   "info": {
      "items": [],
      "original": "",
      "corrected": "",
      "total": 0,
      "checking": "Using mike with no lookups"
   },
   "table": {
      "name": [
         "ike",
         "mike"
      ],
      "maybe": [
         "mike"
      ]
   },
   "common": [],
   "words_info": [
      {
         "word": "ike",
         "text": "unknown",
         "results": [
            {
               "type": "Related",
               "text": "Internet Key Exchange The protocol used to set up a security association in the IPsec protocol suite.",
               "url": "https://duckduckgo.com/Internet_Key_Exchange"
            }
            ...
            ...
            ...
            {
               "type": "Other uses",
               "text": "Ike (given name) Meanings A list of people with the name or nickname.",
               "url": "https://duckduckgo.com/d/Ike_(given_name)"
            }
         ]
      },
      {
         "word": "mike",
         "text": "Mike is a character in the TV series Twin Peaks, portrayed by Al Strobel.",
         "results": [
            {
               "type": "Related",
               "text": "Mike Pompeo An American politician, diplomat, businessman, and attorney who, since April 2018, has been...",
               "url": "https://duckduckgo.com/Mike_Pompeo"
            }
            ...
            ...
            ...
            {
               "type": "See also",
               "text": "Michael Cox Meanings Several people.",
               "url": "https://duckduckgo.com/d/Michael_Cox"
            },
            {
               "type": "See also",
               "text": "Mike Jones Meanings Multiple people.",
               "url": "https://duckduckgo.com/d/Mike_Jones"
            }
         ]
      }
   ],
   "user_info_normal": {
      "data": {},
      "type": "all"
   },
   "user_info_advanced": {
      "data": {},
      "type": "all"
   },
   "user_info_special": {
      "data": {},
      "type": "all"
   }
}

```