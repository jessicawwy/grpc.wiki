# 2022 - 06/09: grpc helloworld example

**Build grpc core and helloworld cpp example under ubuntu 18.0.4**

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
> Refer to https://grpc.io/docs/languages/cpp/quickstart/ for details

Step4: Build helloworld command 
````
cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../.. 
make -j
````

# 2022 - 06/10: Run helloworld example between guest and host

**Run helloworld server in qemu guest and helloworld client in ubuntu host, taking vsock as transport**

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



# 2022 - 06/12: Run AGL pre-built demo image as qemu guest

**Run AGL pre-built demo image using qemu, try to build AGL demo image from source code**

Step1: Download AGL demo image pre-built images:
* [Image-qemuarm64.bin](https://download.automotivelinux.org/AGL/release/marlin/latest/qemuarm64/deploy/images/qemuarm64/Image-qemuarm64.bin)
* [agl-demo-platform-crosssdk-qemuarm64.ext4.xz](https://download.automotivelinux.org/AGL/release/marlin/latest/qemuarm64/deploy/images/qemuarm64/agl-demo-platform-crosssdk-qemuarm64.ext4.xz)


Step2: Launch AGL via the following command:
````
qemu-system-aarch64 -cpu cortex-a57 \
     -machine type=virt,virtualization=on,gic-version=3 \
     -serial mon:stdio \
     -netdev user,id=unet,hostfwd=tcp::2222-:22 \
     -device virtio-net-device,netdev=unet,id=virt-net \
     -drive id=disk0,file=agl-demo-platform-crosssdk-qemuarm64.ext4,if=none,format=raw \
     -device virtio-blk-device,drive=disk0 \
     -soundhw hda \
     -device qemu-xhci \
     -device usb-tablet \
     -device usb-kbd \
     -object rng-random,filename=/dev/urandom,id=rng0 \
     -device virtio-rng-pci,rng=rng0 \
     -device virtio-serial-device \
     -chardev null,id=virtcon \
     -device virtconsole,chardev=virtcon \
     -m 4096 \
     -kernel Image-qemuarm64.bin \
     -append "console=ttyAMA0 root=/dev/vda" \
     -smp 4
````
Refer to https://lore.kernel.org/qemu-devel/87d019tb0u.fsf@linaro.org/T/

(**Deprecated**)Step3: Build AGL image from source code
* Download source code, refer to http://old-docs.automotivelinux.org/docs/en/guppy/getting_started/reference/getting-started/image-workflow-download-sw.html
* Fix "‘SIOCGSTAMP’ undeclared here" build error, refer to https://patchwork.kernel.org/project/qemu-devel/patch/20190617114005.24603-1-berrange@redhat.com/#22706395

(**Deprecated**)Step4: You can find agl-demo-platform-qemuarm64.ext4 and Image-qemuarm64.bin under /build/tmp/deploy/images/qemuarm64, launch via the following command:
````
qemu-system-aarch64 -cpu cortex-a57 \
     -machine type=virt,virtualization=on,gic-version=3 \
     -serial mon:stdio \
     -netdev user,id=unet,hostfwd=tcp::2222-:22 \
     -device virtio-net-device,netdev=unet,id=virt-net \
     -drive id=disk0,file=agl-demo-platform-qemuarm64.ext4,if=none,format=raw \
     -device virtio-blk-device,drive=disk0 \
     -soundhw hda \
     -device qemu-xhci \
     -device usb-tablet \
     -device usb-kbd \
     -object rng-random,filename=/dev/urandom,id=rng0 \
     -device virtio-rng-pci,rng=rng0 \
     -device virtio-serial-device \
     -chardev null,id=virtcon \
     -device virtconsole,chardev=virtcon \
     -m 4096 \
     -kernel Image-qemuarm64.bin \
     -append "console=ttyAMA0 root=/dev/vda" \
     -smp 4
````

**SSH and SCP**

1.Set up port forwarding, 2222 is our setting
``
     -netdev user,id=unet,hostfwd=tcp::2222-:22 \
``

2.Connect via ssh
````
ssh root@localhost -p 2222 'uptime; ls; echo Test;'
15:16:32 up 8 min,  1 user,  load average: 0.09, 0.34, 0.27
app-data
Test

````
3.To copy a file from host to guest

``
scp -P 2222 /path/to/file root@localhost:/path/to/destination
``

> Refer to https://fadeevab.com/how-to-setup-qemu-output-to-console-and-automate-using-shell-script/ for more tips.


# 2022 - 06/13: Build AGL demo image

**Build AGL demo image for virtio "platform" from latest source code**

Step1: Download source code, refer to https://docs.automotivelinux.org/en/master/#0_Getting_Started/2_Building_AGL_Image/5_4_Virtio/
````
repo init -b marlin -u https://gerrit.automotivelinux.org/gerrit/AGL/AGL-repo
repo sync
````


Step2: Build commands
````
source meta-agl/scripts/aglsetup.sh -m virtio-aarch64 -b build-virtio-aarch64 agl-demo
bitbake agl-demo-platform
````

> Two fetch errors in my environment :
> * pipewire
> * wireplumber
> 
> Fix them by changing SRC_URI to:
> * SRC_URI = "git://github.com/PipeWire/pipewire.git;branch=master;protocol=https"
> * SRC_URI = "git://github.com/PipeWire/wireplumber.git;branch=master;protocol=https"


Step3: Launch AGL via the following command:
````
qemu-system-aarch64 -cpu cortex-a57 \
     -machine type=virt,virtualization=on,gic-version=3 \
     -serial mon:stdio \
     -netdev user,id=unet,hostfwd=tcp::${VMN}2222-:22,hostfwd=tcp::${VMN}2375-:2375 \
     -device virtio-net-device,netdev=unet,id=virt-net \
     -drive id=disk0,file=agl-demo-platform-virtio-aarch64.ext4,if=none,format=raw \
     -device virtio-blk-device,drive=disk0 \
     -soundhw hda \
     -device qemu-xhci \
     -device usb-tablet \
     -device usb-kbd \
     -object rng-random,filename=/dev/urandom,id=rng0 \
     -device virtio-rng-pci,rng=rng0 \
     -device virtio-serial-device \
     -chardev null,id=virtcon \
     -device virtconsole,chardev=virtcon \
     -m 4096 \
     -kernel Image-virtio-aarch64.bin \
     -append "console=ttyAMA0 root=/dev/vda" \
     -smp 4 \
     -net nic,model=virtio -net tap,ifname=tap0,script=no,downscript=no
````
> You may meet the rom regions overlap issue, if you are using QEMU emulator version 2.11.1
>
> ````
> rom: requested regions overlap (rom bootloader. free=0x00000000411e1a00, addr=0x0000000040000000)
> qemu-system-aarch64: rom check and register reset failed
> ````
> 
> (**Deprecated**)Update Qemu to 4.1, you can build Qemu-system-aarch64 4.1 locally
> 
> ````
> wget https://download.qemu.org/qemu-4.1.0.tar.xz 
> tar xvJf qemu-4.1.0.tar.xz 
> cd qemu-4.1.0
> ./configure --target-list=aarch64-softmmu --audio-drv-list=alsa,pa
> make
> ````



# 2022 - 06/14: Enable vhost-vsock-device on AGL Image

First, need to update Qemu to 7.0.0, to download and build QEMU 7.0.0:
````
wget https://download.qemu.org/qemu-7.0.0.tar.xz
tar xvJf qemu-7.0.0.tar.xz
cd qemu-7.0.0
./configure --target-list=aarch64-softmmu
make
````
> qemu-4.1.0 has issues to run vhost-vsock-device

Second, using the following command to enable vhost-vsock on AGL guest
````
sudo ./qemu-system-aarch64 -cpu cortex-a57 \
     -machine type=virt,virtualization=on,gic-version=3 \
     -serial mon:stdio \
     -netdev user,id=unet,hostfwd=tcp::${VMN}2222-:22,hostfwd=tcp::${VMN}2375-:2375 \
     -device virtio-net-device,netdev=unet,id=virt-net \
     -drive id=disk0,file=agl-demo-platform-virtio-aarch64.ext4,if=none,format=raw \
     -device virtio-blk-device,drive=disk0 \
     -device intel-hda -device hda-duplex \
     -device qemu-xhci \
     -device usb-tablet \
     -device usb-kbd \
     -object rng-random,filename=/dev/urandom,id=rng0 \
     -device virtio-rng-pci,rng=rng0 \
     -device virtio-serial-device \
     -chardev null,id=virtcon \
     -device virtconsole,chardev=virtcon \
     -m 4096 \
     -kernel Image-virtio-aarch64.bin \
     -append "console=ttyAMA0 root=/dev/vda" \
     -smp 4 \
     -device vhost-vsock-device,id=vhost-vsock-device0,guest-cid=${VMN}
````
> On x86, we use the "-pci" flavour of the device with the default machine, like "vhost-vsock-pci".
> But on aarch64, "vhost-vsock-device" is used which is for "type=virt" machines who use the so-called virtio-mmio method for virtio device.



Demo
````
Run greeter_server on Qemu ubuntu guest

root@virtio-aarch64:/# greeter_server 
Server listening on vsock:-1:1024

````

````
Run greeter_client on ubuntu host

build_ubuntu$ ./greeter_client 
Greet vsock:3:1024
Greeter received: Hello world

```` 
