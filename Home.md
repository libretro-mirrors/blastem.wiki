https://www.retrodev.com/repos/blastem

## Updating
```
git clone git@github.com:libretro-mirrors/blastem.git
git clone https://github.com/frej/fast-export.git
cd fast-export
git checkout v180317
cd ...
hg clone https://www.retrodev.com/repos/blastem blastemhg
cd blastem
../fast-export/hg-fast-export.sh -r ../blastemhg
git push git@github.com:libretro-mirrors/blastem.git master
```