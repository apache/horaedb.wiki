When we make ASF-compliant release, there are [some constraints](https://incubator.apache.org/guides/releasemanagement.html) to follow, this guide will list methods to verify if it's valid.

## Checksums and signatures

There are mainly 3 files in each release, for example
``` bash
apache-horaedb-incubating-rust-client-v2.0.0-src.tar.gz
apache-horaedb-incubating-rust-client-v2.0.0-src.tar.gz.asc
apache-horaedb-incubating-rust-client-v2.0.0-src.tar.gz.sha512
```

After download all files, using following commands to check if they are valid.

> Note: In order to gpg to work, you need to import keys from https://downloads.apache.org/incubator/horaedb/KEYS
```
wget https://downloads.apache.org/incubator/horaedb/KEYS
gpg --import KEYS
```

``` bash
$ sha512sum -c apache-horaedb-incubating-rust-client-v2.0.0-src.tar.gz.sha512 
apache-horaedb-incubating-rust-client-v2.0.0-src.tar.gz: OK

$ gpg --verify apache-horaedb-incubating-rust-client-v2.0.0-src.tar.gz.asc 
gpg: Signature made Wed 12 Jun 2024 11:05:04 AM CST using RSA key ID 08A0BAB4
gpg: Good signature from "jiacai2050@apache.org"
gpg:                 aka "Jiacai Liu <hello@liujiacai.net>"
gpg:                 aka "Jiacai Liu <dev@liujiacai.net>"
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 6F73 4AE4 297C 7F62 B605  4F91 D302 6E5C 08A0 BAB4
```

As you can see, there is a warning in gpg, you can check the fingerprint here https://keys.openpgp.org/
<img width="1051" alt="image" src="https://github.com/apache/horaedb/assets/3848910/b1b77b9a-4e87-49e9-91b3-7dc22d453bbe">


If the fingerprint on the page match what we see in terminal, then we can ensure the signatures is signed by right owner.

If you see other output, then something maybe wrong.


##  No unexpected binary files

``` bash
fd -t file --exclude target --exec file {} \; | grep -v text | grep -v 'image data'
```

This will output files which are not ASCII and UTF-8.

> Note: [fd](https://github.com/sharkdp/fd?tab=readme-ov-file#installation) is required for this check
```
cargo install fd-find
```


## All source files have ASF headers

``` bash
hawkeye check
```

> Note: [hawkeye](https://github.com/korandoru/hawkeye?tab=readme-ov-file#cargo-install) is required for this check
```
cargo install hawkeye
```

## Build from source
- See https://horaedb.apache.org/docs/dev/compile_run/

## Docker Images

See guideline here: https://incubator.apache.org/guides/distribution.html#docker

### horaedb-server
In root directory of this project, execute
```
docker build -t apache/horaedb-server:latest .
```
### horaemeta-server

In `horaemeta` directory of this project, execute
```
docker build -t apache/horaemeta-server:latest .
```