# Important note

* Remember this project is not maintained anymore *

If you are interested in the latest version of `paris-traceroute`, please checkout the new implementation [here](https://github.com/libparistraceroute/libparistraceroute): `libparistraceroute` provides a library dedicated to active network measurement and the new implementation of `paris-traceroute`.

Contributions are welcome, but libparistraceroute team does not maintain this legacy version of `paris-traceroute`.

# Installation

1) Get the sources:

```
mkdir ~/git
cd ~/git
git clone https://github.com/libparistraceroute/paris-traceroute-OLD.git
```

2) Compile the sources:

```
cd ~/git/paris-traceroute-OLD
./autogen.sh
./configure
make
```

3) Run paris-traceroute

```
cd ~/git/paris-traceroute-OLD/src
./paris-traceroute
```