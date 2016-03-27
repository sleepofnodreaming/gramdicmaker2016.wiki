# What Data Do I Need to Create a Data Set?

If you want to create your own training set, you'll need the following:

* A dictionary to evaluate an output. Generally, it may be stored in any format you like, but the standard ones are in the YAML format (you can see dictionary examples in a folder: `evaltools/dictionaries`);
* A corpus of texts and a UniParser grammar to collect a training dictionary draft (see [this](https://github.com/sleepofnodreaming/gramdicmaker2016/wiki/Generating-a-Dictionary)). 

# And How the Evaluation's Performed?

First, you should create a lookup object instance. This is an object having a `look_up()` method with two args: a lexeme and a paradigm name. The return is a boolean: whether the lexeme belongs to the paradigm.

Some dictionaries are provided from "out of the box":

```
evaltools.lookups.LookupDicUdmurt
evaltools.lookups.LookupDicAlbanian
evaltools.lookups.LookupDicKZ
evaltools.lookups.LookupDicKatharevousa
```

If they do not fit, you can read an appropriate YAML dic with the standard `evaltools.lookups.LookupDic` or create your own class having the `look_up()` method.