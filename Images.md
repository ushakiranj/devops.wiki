### Converting vmdk to qcow2 image

apt install qemu-img

qemu-img -v

qemu-img convert -p -f vmdk -O qcow2 .\my_centos7.vmdk .\my_centos7.qcow2