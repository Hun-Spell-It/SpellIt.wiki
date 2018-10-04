## `POST` /language
**Description**: Add a new language
_(optional) We may automatically create a new language when users add a new paradigm (template) or a new word list by checking whether the language exists or not_
### Request Payload Example 
```
{
    data: [
        {
            "lang_name": "English",
            "lang_symbol": "en_US"
        }
    ]
}
```

***

## `POST` /paradigm 
**Description**: Add a new paradigm list (form / template) of a specified language
### Request Payload Example
```
{
    {
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        "root",
        "present_tense",
        "past_tense",
        "participle_tense",
        "gerund"
    ]
}
```
### Response OK 200 - Empty response body

***

## `GET` /paradigm?lang=en_US
**Description**: Get a paradigm list (form / template) of a specified language
### Response Body Example 
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        "root",
        "present_tense",
        "past_tense",
        "participle_tense",
        "gerund"
    ]
}
```

***

## `POST` /words
**Description**: Add a new word (conjugation) list to a specified language by following the paradigm format
### Request Payload Example
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        {
            "root": "jump", 
            "present" "jumps", 
            "past_tense": "jumped",
            "participle_tense": "jumped",
            "gerund": "jumping"
        },
        {
            "root": "walk", 
            "present" "walks", 
            "past_tense": "walked",
            "participle_tense": "walked",
            "gerund": "walking"
        },
        {
            "root": "give", 
            "present" "gives", 
            "past_tense": "gave",
            "participle_tense": "given",
            "gerund": "giving"
        }
    ]
}
```
### Response OK 200 - Empty response body

***

## `GET` /words?language=en_US
**Description**: Get all word (conjugation) list of a specified language 
### Response OK 200 with response body
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        {
            "root": "jump", 
            "present" "jumps", 
            "past_tense": "jumped",
            "participle_tense": "jumped",
            "gerund": "jumping"
        },
        {
            "root": "walk", 
            "present" "walks", 
            "past_tense": "walked",
            "participle_tense": "walked",
            "gerund": "walking"
        },
        {
            "root": "give", 
            "present" "gives", 
            "past_tense": "gave",
            "participle_tense": "given",
            "gerund": "giving"
        }
    ]
}
```