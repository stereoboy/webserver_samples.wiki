# References
* How to Study Web
  * https://www.youtube.com/watch?v=NeEaTeYcFhE&list=PLv2d7VI9OotQ1F92Jp9Ce7ovHEsuRQB3Y
* Flask VS Tornado
  * https://stackshare.io/stackups/flask-vs-tornado
* https://spoqa.github.io/2012/05/07/about-flask-request.html

* Web Developer-roadmap
  * https://roadmap.sh/
  * https://github.com/kamranahmedse/developer-roadmap


* npx/npm/Yarn
  * TODO // Study해서 정리하자!!!
# Web SPA (Single Page Application)
## Angular
* Tensorboard uses Angular
* https://www.youtube.com/watch?v=E-UW8fJBNvs&list=PLs_XsVQJKaBk_JN5RctLmmVrGwEzpzqaj&index=2&frags=wn
## React
* Facebook
* 5 Reasons to use Nodejs with React for Web Development
  * https://www.simform.com/use-nodejs-with-react/#:~:text=Nodejs%20uses%20a%20speed%20optimized,directly%20in%20the%20Nodejs%20environment.
* React.js vs React Native – What's the Difference?
  * https://www.freecodecamp.org/news/react-js-vs-react-native-whats-the-difference/#:~:text=Here's%20the%20main%20difference%20between,%2C%20cross%2Dplatform%20mobile%20applications)
# Web App Framework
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
## How To Create a React + Flask Project
* https://blog.miguelgrinberg.com/post/how-to-create-a-react--flask-project

## Boost.Beast
```
sudo apt-get update
sudo apt-get install -y cmake
sudo apt-get install -y libssl-dev
```
* Boost 1.72.0
  * https://github.com/boostorg/boost
  * download libboost1.72.0 https://www.boost.org/users/history/version_1_72_0.html
  * https://github.com/boostorg/coroutine/pull/45
    * download patch `wget https://www.boost.org/patches/1_72_0/0001-revert-cease-dependence-on-range.patch`
  ```sh
  tar xzvf boost_1_72_0.tar.gz
  patch -p1 < 0001-revert-cease-dependence-on-range.patch  # Apply Patch
  cd boost_1_72_0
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
git checkout develop
```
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
