Create the config file `ubiblk-config-data.yaml`:

```
path: "disk-data.raw"
metadata_path: "disk-data.metadata"
socket: "vhost-data.sock"
queue_size: 32
seg_size_max: 4096
seg_count_max: 1
poll_queue_timeout_us: 500
```

Create a 1G data file with some random data:

```
$ dd if=/dev/random of=disk-data.raw bs=1048576 count=1024
```

Create the metadata file:

```
$ touch disk-data.metadata
$ truncate --size 16M disk-data.metadata
$ ~/projects/ubiblk/target/release/init-metadata --config ubiblk-config-data.yaml
```

Set first stripe as WRITTEN:

```
$ idx=512
$ printf '\3' | dd of=disk-data.metadata bs=1 seek=$idx count=1 conv=notrunc
```

Start the bdev server:

```
~/projects/ubiblk/target/release/remote-bdev-server --metadata disk-data.metadata --image disk-data.raw
```

Start the shell in another window:

```
$  ~/projects/ubiblk/target/release/remote-shell 127.0.0.1:4555
```

In the shell:
```
> dump_stripe 0 0 10
NOT_FETCHED_FROM_REMOTE
> fetch_stripe 0
FETCHED
> dump_stripe 0 0 10
9dc0fc0e6d66d9e9ae98
> dump_stripe 1 0 10
00000000000000000000
> stripe_header 0
0x03 WRITTEN
> stripe_header 1
0x01 NOT_WRITTEN
>
```
```