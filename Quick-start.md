Install tools:

```
$ sudo apt update
$ sudo apt install qemu-utils
```

Download and convert Ubuntu image:

```
$ wget https://cloud-images.ubuntu.com/noble/20250704/noble-server-cloudimg-amd64.img
$ qemu-img convert -p \
  -f qcow2 \
  -O raw \
  noble-server-cloudimg-amd64.img \
  noble-server-cloudimg-amd64.raw
```