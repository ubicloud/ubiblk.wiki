Check if a set of hosts have write through enabled

```
hosts.map { |x| [x.ubid, x.sshable.cmd("ruby -e 'f=\"/var/storage/vhost\"; begin; st=File.stat(f); rp=File.realpath(\"/sys/dev/block/\"+st.dev_major.to_s+\":\"+st.dev_minor.to_s); d=File.basename(rp); b=File.exist?(\"/sys/block/\"+d) ? d : File.basename(File.dirname(rp)); puts File.read(\"/sys/block/\"+b+\"/queue/write_cache\").include?(\"write through\"); rescue; puts false; end'")] }
```