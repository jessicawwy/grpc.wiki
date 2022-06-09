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

