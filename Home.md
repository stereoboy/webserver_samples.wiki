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

## Boost.Beast
```
sudo apt-get update
sudo apt-get install -y cmake
sudo apt-get install -y libssl-dev
```
* Boost 1.71.0
  * https://github.com/boostorg/boost
  * download libboost1.71.0 https://www.boost.org/users/history/version_1_71_0.html
  ```sh
  tar xzvf boost_1_71_0.tar.gz
  cd boost_1_71_0
  ./bootstrap.sh
  ./b2 install
  ```
  * ~download libboost1.72.0 https://www.boost.org/users/download/#live~
  ```sh
  sudo add-apt-repository ppa:mhier/libboost-latest
  sudo apt update
  sudo apt-get install libboost-dev libboost-filesystem-dev \ 
                      libboost-system-dev libboost-coroutine-dev \
                      libboost-chrono-dev libboost-thread-dev
  ```
### Build
```sh
# cmake ..
-- The C compiler identification is GNU 7.4.0
-- The CXX compiler identification is GNU 7.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Looking for pthread_create
-- Looking for pthread_create - not found
-- Check if compiler accepts -pthread
-- Check if compiler accepts -pthread - yes
-- Found Threads: TRUE  
-- Found OpenSSL: /usr/lib/x86_64-linux-gnu/libcrypto.so (found version "1.1.1")  
-- Configuring done
-- Generating done
-- Build files have been written to: /webserver/webserver_samples/beast/build

```
