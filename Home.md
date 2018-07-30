# libretro blastem git mirror

https://www.retrodev.com/repos/blastem

## Updating
```
git clone https://github.com/frej/fast-export.git
cd fast-export
git checkout v180317
cd ...
hg clone https://www.retrodev.com/repos/blastem blastemhg
mkdir blastem
cd blastem
git init
../fast-export/hg-fast-export.sh -r ../blastemhg
git push --force git@github.com:libretro-mirrors/blastem.git master
```