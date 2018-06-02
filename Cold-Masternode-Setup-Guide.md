## Setting up the daemon (Linux host/VPS)
### Follow the [dependencies](https://github.com/zixxcrypto/zixxcore/wiki/Platform-Specific-Environment-Set-up) guide first. Once that is done, complete the following steps:

	apt-get update 
	apt-get install nano htop ufw fail2ban -y 

### Retrieving the GNU/Linux wallet and RPC clients:

	cd
	wget https://github.com/zixxcrypto/zixxcore/releases/download/v0.16.4/zixxd
	wget https://github.com/zixxcrypto/zixxcore/releases/download/v0.16.4/zixx-cli
	chmod +x zixx{d,-cli}
	./zixxd -daemon

This process can take a few minutes... but once complete, run the command below to generate your masternode's private key.

	./zixx-cli masternode genkey

Save this key to a **safe** text file on your **local** machine.

### Preparing the configuration file
Stop the local Zixx daemon first, since we will be changing the configuration file.

	./zixx-cli stop

Change the Zixx configuration file to add information about your masternode

	nano .zixx/zixx.conf

Once the editor opens, add the following contents:

	masternode=1
	masternodeprivkey=[THE GEN KEY YOU SAVED]
	server=1
	bind=[YOUR VPS IPV4 ADDRESS]
	rpcport=[ANY LOCALLY UNIQUE HIGH PORT, EG: 1234]
	rpcuser=[long random string you dont need to remember]
	rpcpassword=[long random string you dont need to remember]

Save the file by pressing Ctrl-O, and quit by pressing Ctrl-X

Restart the Zixx daemon. It should load the new configuration entries changed above:

	./zixxd -daemon 

### High-Availability/Restart mechanism
To ensure your Masternode restarts with your VPS/Linux machine, a _cron_ entry should be added to your Linux system:

	crontab -e

Select the option 2 (nano) if this is your first time running this editor.

Navigate to the bottom of the file and paste the following:

	@reboot ./zixxd -daemon

It's important to add **two blank lines** at the end of the file!
Save your cron entries by following the previous steps; that is, by pressing Ctrl-O and quit by pressing Ctrl-X

### Optional Step - Verification
To ensure your Masternode is working as expected, we can use the Linux tool _watch_ to poll the state of the masternode until we confirm it's functional. To do so, we can use the command below:

	watch ./zixx-cli masternode status

Once it shows "Masternode Started", we are live!
To exit the _watch_ command, press Crtl-c.


## Setting up the controlling wallet (Windows, MacOS or Linux)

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