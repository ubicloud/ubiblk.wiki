### Boot Image & Cloudinit Setup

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

Create `cloudinit.iso:

```
$ wget https://raw.githubusercontent.com/cloud-hypervisor/cloud-hypervisor/refs/heads/main/test_data/cloud-init/ubuntu/local/network-config
$ wget https://raw.githubusercontent.com/cloud-hypervisor/cloud-hypervisor/refs/heads/main/test_data/cloud-init/ubuntu/local/meta-data
$ wget https://raw.githubusercontent.com/cloud-hypervisor/cloud-hypervisor/refs/heads/main/test_data/cloud-init/ubuntu/local/user-data

$ mkdosfs -n CIDATA -C cloudinit.img 8192
$ mcopy -oi cloudinit.img -s ./user-data ::
$ mcopy -oi cloudinit.img -s ./network-config ::
$ mcopy -oi cloudinit.img -s ./meta-data ::
```

### Ubiblk backend setup

Create `ubiblk-config.yaml` with following contents:

```
path: "disk.raw"
metadata_path: "disk.metadata"
image_path: "noble-server-cloudimg-amd64.raw"
socket: "vhost.sock"
num_queues: 4
queue_size: 256
seg_size_max: 4096
seg_count_max: 1
poll_queue_timeout_us: 500
device_id: "vm123456"
direct_io: true
```

Create `disk.raw` and `disk.metadata`:

```
$ touch disk.raw
$ truncate --size 4G disk.raw
$ touch disk.metadata
$ truncate --size 8M disk.metadata
```

Increase Rust log level to see more info in the following commands:

```
$ export RUST_LOG=debug
```

Initialize metadata:

```
$ ~/projects/ubiblk/target/release/init-metadata --config ubiblk-config.yaml
```

Start ubiblk:

```
$ ~/projects/ubiblk/target/release/vhost-backend --config ubiblk-config.yaml

```

This will:

- Create a copy-on-write disk, with CoW metadata in `disk.metadata`, disk data in `disk.raw`, and `noble-server-cloudimg-amd64.raw` as the base image for CoW.
- Expose the disk using the vhost-user-blk protocol via `vhost.sock`. This will be used by Cloud-Hypervisor to connect to the disk.

### Start Cloud-Hypervisor

In a separate window and in the same directory as you started Ubiblk.

Download cloud-hypervisor:

```
$ wget https://github.com/cloud-hypervisor/cloud-hypervisor/releases/download/v35.0/cloud-hypervisor
$ chmod a+x cloud-hypervisor
```

Download the firmware:

```
$ wget https://github.com/ubicloud/build-edk2-firmware/releases/download/edk2-stable202408-x64/CLOUDHV-x64.fd
```

Start the VM:

```
sudo ./cloud-hypervisor \
    --kernel ./CLOUDHV-x64.fd \
    --disk path=cloudinit.img \
    --disk vhost_user=true,socket=vhost.sock,num_queues=4,queue_size=64 \
    --cpus boot=4 \
    --memory size=1G,hugepages=on,shared=true \
    --net       "tap=,mac=12:34:56:78:90:ab" \
    --serial tty \
    --console off
```

Login with username `cloud`, password `cloud123`.

When done, do `sudo shutdown now` inside the VM.
