## Examples
### HttpServer
```sh
./HttpServer ./http_root/
p.path().string()=./http_root/favicon.ico
	/favicon.ico
p.path().string()=./http_root/index.html
	/
Serving ./http_root/ over HTTP a 3000
HttpRequest url=/
HttpRequest url=/favicon.ico
HttpRequest url=/
HttpRequest url=/test.html
Did not find file: /test.html

```