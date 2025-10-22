git clone --recurse-submodules git@github.com:Amanchik0/fin-monorepo.git



gir clone 
git submodule update --init --recursive


for update 

git submodule update --remote --merge


and if u wanna upd only 1 submodule 
cd fin-core
git pull origin main
cd ..
git add fin-core
git commit -m "update fin-core to latest"
