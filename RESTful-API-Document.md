## `POST` /language
**Description**: Add a new language(s)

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
**Description**: Add new paradigm list(s) (form / template) of a specified language

(We may add either one paradigm at a time or multiple paradigms at a time)
### Request Payload Example
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        {
            "paradigm_name": "verb",
            "slots": [
                "root",
                "present_tense",
                "past_tense",
                "participle_tense",
                "gerund"
            ]
        },
        {
            "paradigm_name": "noun",
            "slots": [
                "root",
                "singular",
                "plural"
            ]
        }
    ]
}
```
### Response OK 200 - Empty response body

***
## `GET` /paradigm?lang=en_US
**Description**: Get all paradigm lists of a specified language
[Not sure if we need this one? - let's discuss]
### Response Body Example 
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        {
            "paradigm_name": "verb",
            "slots": [
                "root",
                "present_tense",
                "past_tense",
                "participle_tense",
                "gerund"
            ]
        },
        {
            "paradigm_name": "noun",
            "slots": [
                "root",
                "singular",
                "plural"
            ]
        }
    ]
}
```

## `GET` /paradigm?lang=en_US&paradigm_name=verb
**Description**: Get a specific paradigm list (form / template) of a specified language
### Response Body Example 
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US"
    },
    "data": [
        {
            "paradigm_name": "verb",
            "slots": [
                "root",
                "present_tense",
                "past_tense",
                "participle_tense",
                "gerund"
            ]
        }
    ]
}
```

***

## `POST` /words
**Description**: Add a new word list to a specified paradigm and language - a format (keys) must align to the defined paradigm
### Request Payload Example 1
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US",
        "paradigm_name": "verb"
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
### Request Payload Example 2
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US",
        "paradigm_name": "noun"
    },
    "data": [
        {
            "root": "fox", 
            "singular" "fox", 
            "plural": "foxes"
        },
        {
            "root": "dog", 
            "present" "dog", 
            "past_tense": "dogs"
        }
    ]
}
```
### Response OK 200 - Empty response body

***

## `GET` /words?language=en_US&paradigm_name=verb
**Description**: Get all words (conjugations) of a specified language 
### Response OK 200 with response body
```
{
    "meta": {
        "lang_name": "English",
        "lang_symbol": "en_US",
        "paradigm_name": "verb"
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