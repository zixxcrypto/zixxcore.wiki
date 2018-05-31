If you masternode is not paying, then go to your linux vps and run this script. you can copy the whole thing and paste it into putty with a right click, each command will execute after the other.

 
***

>  cd

>  killall zixxd

>  rm zixxd

> rm zixx-cli 

>  cd /root/.zixx

>  rm -rf peers.dat banlist.dat mncache.dat blocks mnpayments.dat chainstate governance.dat netfulfilled.dat fee_estimates.dat debug.log db.log

>  cd

>  wget https://github.com/zixxcrypto/zixxcore/releases/download/v0.16.4/zixxd

>  wget https://github.com/zixxcrypto/zixxcore/releases/download/v0.16.4/zixx-cli

>  chmod +x zixxd zixx-cli

>  ./zixxd -daemon

>  watch ./zixx-cli getblockcount

> #
***


Then on your windows machine, delete the old zixx exe and download the latest windows wallet from :
https://github.com/zixxcrypto/zixxcore/releases/download/v0.16.4/zixx-qt.exe

Once the wallet starts go to tools -> wallet repair -> and click on reindex wallet.

If you are only doing this now, then you will also need to hit start on your windows wallet to restart your masternode.

ONLY PRESS START FROM A CONTROLLER WALLET THAT IS FULLY SYNCED(