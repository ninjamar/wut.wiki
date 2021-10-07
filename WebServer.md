Wut has a webserver
```python3
from wut import WebServer
def entrypoint(req):
  header = '200 OK\r\r\n'
  content = 'Hello, World!'
  return header, content

wut.WebServer(entrypoint)
```