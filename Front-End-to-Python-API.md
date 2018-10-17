## `POST` /language-list
**Description**: Get a list of languages

### Request Payload Example 
```
{}
```
### Response Payload Example
```
{
  "languages": [English, Spanish]
}
```

***

## `POST` /paradigm-list
**Description**: Get the full list of paradigms for a given language

### Request Payload Example
```
{
  "language_name": "English"
}
```
### Response Payload Example
```
{
  "paradigms": [noun1, verb1, noun2, verb2]
}
```

***
## `POST` /root-word-list
**Description**: Get all roots of a specified paradigm
### Request Payload Example 
```
{
  "paradigm_name": Verb
}
```
### Response Payload Example
```
{
  "roots": [run, jump, crawl]
}
```


***
## `POST` /word-form-list
**Description**: Get all word forms of a specified root
### Request Payload Example 
```
{
  "paradigm_root": run
}
```
### Response Payload Example
```
{
  "word_data": {root: run, plural: runs, continuous: running}
}
```

***
## `POST` /paradigm-slots
**Description**: Get all standard slots of a specified paradigm
### Request Payload Example 
```
{
  "paradigm_name": verb
}
```
### Response Payload Example
```
{
  "paradigm_slots": {root, plural, continuous}
}
```



