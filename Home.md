https://www.retrodev.com/repos/blastem

## Updating
```
git clone git@github.com:libretro-mirrors/blastem.git
git clone --branch="v180317" https://github.com/frej/fast-export.git
hg clone https://www.retrodev.com/repos/blastem blastemhg
cd blastem
../fast-export/hg-fast-export.sh -r ../blastemhg
git push git@github.com:libretro-mirrors/blastem.git master
```