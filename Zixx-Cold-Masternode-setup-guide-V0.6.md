# Follow the  [Dependencies](https://github.com/zixxcrypto/zixxcore/wiki/Platform-Specific-Environment-Set-up) guide first. once that is done, complete the following steps.

	apt-get update 

	apt-get install nano htop ufw fail2ban -y 

# install linux masternode

	cd

	wget https://github.com/zixxcrypto/bin/releases/download/ZIXX-0.16.01/zixxd

	wget https://github.com/zixxcrypto/bin/releases/download/ZIXX-0.16.01/zixx-cli

	chmod +x zixxd zixx-cli

	./zixxd -daemon

# wait a few minutes for the wallet to be built

	./zixx-cli masternode genkey

# save gen key  to a text file on your windows machine

	./zixx-cli stop

	nano .zixx/zixx.conf

# in the file that opens type the following

	masternode=1

	masternodeprivkey=[THE GEN KEY YOU SAVED]

	bind=[YOUR VPS IPV4 ADDRESS]

	rpcport=[ANY LOCALLY UNIQUE RPC PORT, EG: 1234]

	rpcuser=[long random string you dont need to remember]

	rpcpassword=[long random string you dont need to remember]

	server=1

# hit ctrl-x , y then enter to save and exit nano

	./zixxd -daemon 

# now we add a crontab task so that your masternode will restart if your vps gets rebooted, and fix the sentinel bug

	crontab -e

# select option 2 (Nano) if this is the first time you have run crontab

# hold the down arrow untill you come to the bottom of the file

# paste in the following

	@reboot ./zixxd -daemon

# be sure to add two blank lines on the crontab file after the last command

# hit ctrl-x , y then enter to save and exit nano

# finally set a watch, so you can easily see when you masternode starts working

	watch ./zixx-cli masternode status


# once you finish the next section this will change to “Masternode started”

# to exit the watch hit ctrl+c

####################################

Now on your windows machine, in the masternode tab, unlock your wallet and then hit create masternode.

Doing this will send 1000 coins in your account to a newly created account in your wallet. So you only ever need to press this once per masternode.

On the debug screen of the wallet type:

	masternode outputs

This will show you the valid 1000 coin transactions that can be used as masternodes. Take note of the last number, usually a 0 or a 1.

one its done, open up your masternode.conf and replace the masternode genkey with the one that you saved from the linux setup, and the ip with your vps ip, 

There is a bug in 16.01 which means that the final number, the tx index, is always generated as zero. So replace that with the number you got from the masternode output.

you can also change the masternode label if you like.

Save and restart your wallet

You will need to wait until the coins hit 15 confirmations before you can start it. This will take around half an hour.

you should see your node in the masternode section. 

It is very important that your wallet is fully finished syncing before you start the node from the controller wallet.

Oncve the wallet is finished synching, hit start all, or select it and hit start if you want to start a specific one.

It should say pre-enabled

Wait about 20 minutes 

it will change to enabled

Boom! 

Your very own Zixx masternode.

Look after it, and it will look after you!