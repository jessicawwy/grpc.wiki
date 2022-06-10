# 2022 - 06/09

Step1: Forked from grpc/grpc

Step2: Download via 
````
git clone --recurse-submodules -b v1.46.3 --depth 1 --shallow-submodules https://github.com/jessicawwy/grpc.git
````
Step3: Build gRPC command 
````
cmake -DgRPC_INSTALL=ON -DgRPC_BUILD_TESTS=OFF -DCMAKE_INSTALL_PREFIX=$MY_INSTALL_DIR ../.. 
make -j 
sudo make install
````
_Refer to https://grpc.io/docs/languages/cpp/quickstart/ for details_

Step4: Build helloworld command 
````
cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../.. 
make -j
````

# 2022 - 06/10

Step1: Cherry pick Vsock patch: https://android-review.googlesource.com/c/platform/external/grpc-grpc/+/1205919

Step2: Local debugging and verification
````
Run greeter_server on Qemu ubuntu guest

./greeter_server
Server listening on vsock:-1:1024
````
````
Run greeter_client on ubuntu host

./greeter_client 
Greet vsock:3:1024
Greeter received: Hello world

````
Step3: Submit: https://github.com/grpc/grpc/commit/9dff17f15c77efac704814f0f059c0bf61dd2010