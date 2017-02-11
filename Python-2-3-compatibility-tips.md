Making games that run under both Python 2 and Python 3.

## Pickling

Importing:

    try:
    	import cPickle as pickle
    except ImportError:
    	import pickle

Serializing (`2` should be `pickle.HIGHEST_PROTOCOL` in the lowest version of Python you want to support. It's `2` in Python 2.7.):

    pickle.dump(obj, open(filename, "wb"), 2)

Deserializing:

    obj = pickle.load(open(filename, "rb"))