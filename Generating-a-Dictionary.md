# How can I get a dictionary draft?

First, you'll need at least a part of a UniParser grammar of a language you want to process: descriptions of paradigms you like to process, and a description of stem conversions, if there are any.

Then you can configure a dictionary collector this way:

```
from grdicmaker_api import DataTransformer
dc = DictionaryCollector(u"paradigms.txt", u"conversions.txt", agglutinative=True)
```

If there's no conversion, the second arg can be omitted.

The last argument, `agglutinative`, should equal to `True` if agglutinational model is leading in a language (and `False`, otherwise). 

If you do not want to process some paradigms, you can specify their names in an array:

`dc = DictionaryCollector(u"paradigms.txt", relevantParadigms=["V-hard"], agglutinative=True)`