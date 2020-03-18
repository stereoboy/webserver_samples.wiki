## Why uWebSockets? Its Reference Usages
* Udacity Self-Driving Car Nanodegree's Simulation uses uWebSockets (v0.13.0) (https://github.com/udacity/CarND-Path-Planning-Project)
* NVIDIA's ISAAC WebViwer called `sight` is based on uWebSockets (v0.14.8)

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