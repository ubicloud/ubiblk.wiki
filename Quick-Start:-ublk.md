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

### Prepare and start the disk on target VM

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

Put the following in `disk.conf` (replace the IP in `stripe_source.address` with source VM's IP):

```
[device]
data_path="disk.raw"
metadata_path="metadata"
track_written=true

[danger_zone]
enabled = true
allow_unencrypted_disk = true
allow_inline_plaintext_secrets = true

[stripe_source]
type = "remote"
address = "148.251.29.228:4555"
autofetch = true

[stripe_source.psk]
identity = "client1"
secret.ref = "psk"

[secrets.psk]
source.inline = "0123456789012345"
```

Initialize metadata:

```
init-metadata -f disk.conf
```

Start the ublk device:

```
sudo RUST_LOG=info ublk-backend -f disk.conf --device-symlink ./disk.dev
```

Mount:

```
mkdir mnt && sudo mount ./disk.dev mnt
```

Verify the file is there:

```
cat mnt/hello.txt
```

### Security Notes

In above we ignored security for simplicity. In production, disk must be encrypted and secrets shouldn't be written to disk in plaintext format.

To pass secrets, we do the following in Rhizome:

1. Secrets in `disk.conf` are KEK encrypted and KEK is passed via a pipe.
2. Secrets in listen config (the additional config passed to `remote-stripe-server`) are plaintext and danger zone is enabled, but listen config is passed via stdin. See `RemoteStorageServer#run` in https://github.com/ubicloud/ubicloud/blob/main/rhizome/host/lib/remote_storage_server.rb: It gets two config files, disk config from disk path & KEK encrypted, listen config via stdin.

