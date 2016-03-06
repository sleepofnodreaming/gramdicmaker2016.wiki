# JSON-like structures

You can get `DictionaryCollector`'s contents in two `json`-like formats: extended and normal. Normal is recommended when you just want to get a dic (and looks like a standard export to JSON!), and an extended format contains additional info necessary for machine learning purposes. 

## "Normal" format

To get a normal JSON with a paradigm's lexemes, call `get_paradigm()` method of the collector. The format:

```
[ 
 {
  "дертіміз.": {
   ".ге": {
    "freq": 1, 
    "gr": [
     "sg,dat"
    ]
   }
  }
 }, 
...
]
```

## Extended JSON

To get an extended `json` structure, call `get_extended_paradigm()` method. 

The format:

```
[
 {
  "lex": {
   "дертіміз.": {
    ".ге": {
     "freq": 1, 
     "gr": [
      "sg,dat"
     ]
    }
   }
  }, 
  "paradigm": "N-soft"
 },
...
]
```
