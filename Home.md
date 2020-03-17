Welcome to the webserver_samples wiki!
## cam_webserver
### References
* https://www.instructables.com/id/Video-Streaming-Web-Server/

## flask-video-streaming
### References
* https://blog.miguelgrinberg.com/post/video-streaming-with-flask
* https://blog.miguelgrinberg.com/post/flask-video-streaming-revisited
```
sudo CAMERA=opencv python3 app.py
```

## beast
```
sudo apt-get update
sudo apt-get install -y cmake
sudo apt-get install -y libssl-dev
```
### Boost
* https://github.com/boostorg/boost
* download libboost1.71.0 https://www.boost.org/users/history/version_1_71_0.html
``
tar xzvf boost_1_71_0.tar.gz
cd boost_1_71_0
./bootstrap.sh
./b2 install
``
* ~download libboost1.72.0 https://www.boost.org/users/download/#live~
```
sudo add-apt-repository ppa:mhier/libboost-latest
sudo apt update
sudo apt-get install libboost-dev libboost-filesystem-dev \ 
                      libboost-system-dev libboost-coroutine-dev \
                      libboost-chrono-dev libboost-thread-dev
```
