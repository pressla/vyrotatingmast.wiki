# change a driver code and recompile gpsd

git clone into "vy-gpsd-3.11" directory - same name than folder in gpsd build tree

git clone buildtree into "ow1505"

## change .c file and overwrite original code, compile all
cp -R ~/git/vy-gpsd-3.11 ~/git/ow1505/build_dir/target-mips_34kc_uClibc-0.9.33.2

make package/gpsd/clean

make package/gpsd/compile V=s --->this breaks due to code missing ??

cp -R ~/git/vy-gpsd-3.11 ~/git/ow1505/build_dir/target-mips_34kc_uClibc-0.9.33.2

make package/gpsd/compile V=s

## copy the .so file to the box
box: /etc/init.d/gpsd stop

scp build_dir/target-mips_34kc_uClibc-0.9.33.2/vy-gpsd-3.11/libgpsd.so.31 root@192.168.10.1:/usr/lib

box: /etc/init.d/gpsd start

add debug parameter to init.d/gpsd : -D99




