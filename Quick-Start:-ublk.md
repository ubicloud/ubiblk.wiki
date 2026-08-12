### First version of the disk

In a new VM we'll create a 2G disk, mount it, and write some data on it.

Create an Ubuntu 26.04 VM and then install requirements:

```
sudo modprobe ublk_drv

curl -sL https://github.com/ubicloud/ubiblk/releases/download/v0.5.1/ubiblk-x64.tar.gz \
  | sudo tar xz -C /usr/local/bin
```

Prepare the disk:

```
truncate -s 2G disk.raw
truncate -s 8M metadata
vi disk.conf
```

Put the following in `disk.conf`:

```
[device]
data_path="disk.raw"
metadata_path="metadata"
track_written=true

[danger_zone]
enabled = true
allow_unencrypted_disk = true
```

Initialize metadata:

```
init-metadata -f disk.conf
```

Start the ublk device:

```
sudo RUST_LOG=info ublk-backend -f disk.conf --device-symlink ./disk.dev
```

Make a file system and mount:

```
sudo mkfs.ext4 ./disk.dev
mkdir mnt && sudo mount ./disk.dev mnt
```

Write a file & sync:

```
echo "Hello, World!" | sudo tee mnt/hello.txt
sudo sync
```

Unmount:

```
sudo umount mnt
```

### Prepare for move

1. Stop ublk-backend
2. Create the server config `listen.conf`:

```
[server]
address = "0.0.0.0:4555"

[server.psk]
identity = "client1"
secret.ref = "psk"

[secrets.psk]
source.inline = "0123456789012345"

[danger_zone]
enabled = true
allow_inline_plaintext_secrets = true
```

3. Start the server:

```
RUST_LOG=info remote-stripe-server -f disk.conf --listen-config listen.conf
```

### Start the disk on target VM

