# How can I get a dictionary draft?

First, you'll need at least a part of a UniParser grammar of a language you want to process: a descriptions of paradigms you like to process, and a description of stem conversions, if there are any.

Then you can configure a dictionary collector this way:

`from grdicmaker_api import DataTransformer`

`dc = DictionaryCollector(u"paradigms.txt", u"conversions.txt", agglutinative=True)`

If there are no conversions, the second arg should look this way:

`dc = DictionaryCollector(u"paradigms.txt", u"", agglutinative=True)`


