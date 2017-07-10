### # Python2 to 3 transition  

At this page Python2 to 3 transition will be documented.

Procedure with [/Utils/ExtendedUnitTestCase.py](https://github.com/dmwm/WMCore/blob/master/src/python/Utils/ExtendedUnitTestCase.py) :

example:

    # python2
    rdict = {}
    for key, val in rdict.iteritems():

    # python3
    rdict = {}
    for key, val in rdict.items():