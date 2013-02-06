Some of these fixes may be specific to my environment but it will be good to document.

### Environment
Linux 3.2.0-37-generic #58-Ubuntu SMP Thu Jan 24 15:28:10 UTC 2013 x86_64 x86_64 x86_64 GNU/Linux

### JDK
java version "1.6.0_38"
Java(TM) SE Runtime Environment (build 1.6.0_38-b05)
Java HotSpot(TM) 64-Bit Server VM (build 20.13-b02, mixed mode)

### Python
Python 2.7.3

Here is a list of changes that I did in my environment.

### Issue:1
Traceback (most recent call last):
File "py/junit.py", line 2, in 
import h2o
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 2, in 
import requests, psutil, argparse, sys, unittest
ImportError: No module named psutil

###Solution
Install python-util- sudo apt-get install python-psutil

###Issue:2
Running: python py/junit.py
testAll (__main__.JUnit) ... 
Shutdown didn't work for local node? : - http://192.168.1.8:54321/. Will kill though

Shutdown didn't work for local node? : - http://192.168.1.8:54324/. Will kill though
ERROR

ERROR: testAll (__main__.JUnit)
Traceback (most recent call last):
File "py/junit.py", line 8, in testAll
h2o.build_cloud(node_count=2)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 299, in build_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 448, in stabilize_cloud
node.wait_for_node_to_accept_connections(timeoutSecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 962, in wait_for_node_to_accept_connections
retryDelaySecs=0.1) # but normally it is very fast
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 920, in stabilize
if test_func(self):
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 947, in test
conn_err = e.args[0].errno
AttributeError: 'MaxRetryError' object has no attribute 'errno'

Ran 1 test in 2.049s

FAILED (errors=1)

### Solution
Change line 947 to-
conn_err = e.args[0]
Reference: http://stackoverflow.com/questions/8296411/is-socket-error-handling-different-in-python-2-5-than-2-7

### Issue:3
Running: python py/junit.py
testAll (__main__.JUnit) ... 
Shutdown didn't work for local node? : - http://192.168.1.8:54321/. Will kill though

Shutdown didn't work for local node? : - http://192.168.1.8:54324/. Will kill though
ERROR

ERROR: testAll (__main__.JUnit)
Traceback (most recent call last):
File "py/junit.py", line 8, in testAll
h2o.build_cloud(node_count=2)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 299, in build_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 448, in stabilize_cloud
node.wait_for_node_to_accept_connections(timeoutSecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 962, in wait_for_node_to_accept_connections
retryDelaySecs=1) # but normally it is very fast
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 920, in stabilize
if test_func(self):
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 942, in test
n.get_cloud()
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 544, in get_cloud
a = self.__check_request(requests.get(self.__url('Cloud.json')))
File "/usr/local/lib/python2.7/dist-packages/requests/api.py", line 55, in get
return request('get', url, **kwargs)
File "/usr/local/lib/python2.7/dist-packages/requests/api.py", line 44, in request
return session.request(method=method, url=url, **kwargs)
File "/usr/local/lib/python2.7/dist-packages/requests/sessions.py", line 279, in request
resp = self.send(prep, stream=stream, timeout=timeout, verify=verify, cert=cert, proxies=proxies)
File "/usr/local/lib/python2.7/dist-packages/requests/sessions.py", line 374, in send
r = adapter.send(request, **kwargs)
File "/usr/local/lib/python2.7/dist-packages/requests/adapters.py", line 209, in send
raise ConnectionError(e)
ConnectionError: HTTPConnectionPool(host='192.168.1.8', port=54323): Max retries exceeded with url: /Cloud.json (Caused by : [Errno 111] Connection refused)

Ran 1 test in 2.059s

FAILED (errors=1)

### Solution
As mentioned in the comment, I commented "raise"-
 110 is a timeout: I'm getting sometimes from my ubuntu to centos
 if there's a raise, we end up waiting for timeout before seeing it!
 raise

### Issue:4
ERROR: testAll (__main__.JUnit)
Traceback (most recent call last):
File "py/junit.py", line 8, in testAll
h2o.build_cloud(node_count=2)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 299, in build_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 448, in stabilize_cloud
node.wait_for_node_to_accept_connections(timeoutSecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 962, in wait_for_node_to_accept_connections
retryDelaySecs=0.1) # but normally it is very fast
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 920, in stabilize
if test_func(self):
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 942, in test
n.get_cloud()
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 544, in get_cloud
a = self.__check_request(requests.get(self.__url('Cloud.json')))
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 520, in __check_request
if e in rjson:
TypeError: argument of type 'instancemethod' is not iterable

Ran 1 test in 3.858s

FAILED (errors=1)

### Solution
Fixed at two places- 520 and 529-
520: if e in rjson():
529: if w in rjson():

Reference: http://bytes.com/topic/python/answers/883281-typeerror-function-object-not-iterable

### Issue:5
Running: python py/junit.py
testAll (__main__.JUnit) ... ERROR

ERROR: testAll (__main__.JUnit)
Traceback (most recent call last):
File "py/junit.py", line 8, in testAll
h2o.build_cloud(node_count=2)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 299, in build_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 448, in stabilize_cloud
node.wait_for_node_to_accept_connections(timeoutSecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 962, in wait_for_node_to_accept_connections
retryDelaySecs=0.1) # but normally it is very fast
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 920, in stabilize
if test_func(self):
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 942, in test
n.get_cloud()
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 547, in get_cloud
consensus = a['consensus']
TypeError: 'instancemethod' object has no attribute '__getitem__'

Ran 1 test in 4.012s

FAILED (errors=1)

Solution
Changed these lines-
547: consensus = a()['consensus']
locked = a()['locked']
cloud_size = a()['cloud_size']
cloud_name = a()['cloud_name']
node_name = a()['node_name']

###Issue:6
Running: python py/junit.py
testAll (__main__.JUnit) ... ERROR

ERROR: testAll (__main__.JUnit)
Traceback (most recent call last):
File "py/junit.py", line 8, in testAll
h2o.build_cloud(node_count=2)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 299, in build_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 490, in stabilize_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 920, in stabilize
if test_func(self):
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 453, in test
consensus = c['consensus']
TypeError: 'instancemethod' object has no attribute '__getitem__'

Ran 1 test in 3.866s

FAILED (errors=1)

### Solution
Changed-

453: consensus = c()['consensus']
locked = c()['locked']
cloud_size = c()['cloud_size']
cloud_name = c()['cloud_name']
node_name = c()['node_name']

### Issue:7
Running: python py/junit.py
testAll (__main__.JUnit) ... ERROR

ERROR: testAll (__main__.JUnit)
Traceback (most recent call last):
File "py/junit.py", line 8, in testAll
h2o.build_cloud(node_count=2)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 299, in build_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 490, in stabilize_cloud
timeoutSecs=timeoutSecs, retryDelaySecs=retryDelaySecs)
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 920, in stabilize
if test_func(self):
File "/home/anuj/Documents/tools/h2o/src/py/h2o.py", line 459, in test
cnodes = c['nodes'] # list of dicts
TypeError: 'instancemethod' object has no attribute '__getitem__'

Ran 1 test in 3.936s

FAILED (errors=1)

### Solution
Similar issue-
459: cnodes = c()['nodes'] # list of dicts

And it works-

cleaning...

wiping tmp... building classes... Note: test-src/test/ExprTest.java uses or overrides a deprecated API. Note: Recompile with -Xlint:deprecation for details. Note: Some input files use unchecked or unsafe operations. Note: Recompile with -Xlint:unchecked for details. creating jar file... lib/h2o_core.jar building initializer... ~/Documents/tools/h2o/src/lib ~/Documents/tools/h2o/src ~/Documents/tools/h2o/src creating jar file... build/h2o.jar copying jar file... build/h2o.jar to build/h2o-11.40.06-020513.jar Running junit tests...
Running: python py/junit.py
testAll (__main__.JUnit) ... ok

Ran 1 test in 27.410s

OK