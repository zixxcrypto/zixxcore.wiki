It possible to run several masternodes from one VPS. Each masternode requires its own unique IPV4 address. Contact your VPS provider to ask them how you can add one to your machine. Each masternode also requires its own transaction of exactly 1000 Zixx, held in the controller wallet.

You only ever need one copy of the programs. One zixxd.
You can have as many nodes of a coin running on a single vps as you have IP's on that machine.

You only need to duplicate the ".zixx" folder.

Here is how you can do it.

First, stop the first masternode. 

**### If you stop the wallet of an active masternode, you have only a few minutes to start it again before you lose you place in the queue, and have to restart the masternode. This happens after about 15-20 minutes. So make sure you have time to finish all of these commands before stopping your masternode.**

`./zixx-cli stop`

Then you rename the .zixx folder to .zixx01

`cd

mv .zixx .zixx01`

Next, copy the .zixx01 folder 

`cp -r .zixx01 .zixx02`

Now you need to edit the .conf folder for .zixx01

`nano .zixx01/zixx.conf`

You need to add two lines. The first specifies the IP address that this node should use, the second specifies the remote protocol command port to listen to for commands. The rpc port can be any unused port on your vps. Replace the 123.456.789.000 below with the ip you want to bind to this masternode.


`bind=123.456.789.000 `

`rpcport=50001`

Now save and exit nano. Hit ctrl + x, then y, then enter.

Now it's time to restart the first wallet. To pass any command to the first wallet now requires that you explicitly state which node you are sending the command to. You must specify the data location, as well as the .conf file location.

So to start the first mn, type:
`./zixxd -datadir=/root/.zixx01 -config=/root/.zixx01/zixx.conf -daemon`

**### As long as you completed the above steps within 15 minutes, you do not need to restart the masternode from the controller wallet.**

Now, to set up your second node.

first we need to delete some things from .zixx02 that we copied, but don't need.


`cd .zixx02`

`rm wallet.dat`

`rm zixx.conf`

`rm backups -r`

Now you can copy .zixx02 as many times as you need to. If you have 4 masternodes to set up (and 4 IPs) type:

`cp -r .zixx02 .zixx03` 

`cp -r .zixx02 .zixx04` 

Do this for as many masternodes as you plan on setting up on this vps.

Now you need to set up the .conf file for the new masternodes.

`nano .zixx02/zixx.conf`

for each of the new .zixx folders, edit the conf files and add the following lines
add the conf details, including the IP, and unique RPC port. **Increment the RPC port by one for each of your masternodes**


`rpcport=50002`

`bind=[your ip address]`

`rpcuser=[your rpc user, make it long and complex, but avoid special characters]`

`rpcpassword=[your rpc password, make it long and complex, but avoid special characters]`

Save and exit nano as before:  Hit ctrl + x, then y, then enter.

Now you start your new wallets. You need to specify which one you are sending commands to remember.

`./zixxd -datadir=/root/.zixx02 -config=/root/.zixx02/zixx.conf -daemon `

`./zixxd -datadir=/root/.zixx03 -config=/root/.zixx03/zixx.conf -daemon `

`./zixxd -datadir=/root/.zixx04 -config=/root/.zixx04/zixx.conf -daemon `

You will need to give them a few minutes to generate their wallets and catch up to the latest block.

type:

`watch ./zixx-cli -datadir=/root/.zixx02 -config=/root/.zixx02/zixx.conf getblockcount`

This will show up as an error about "building wallet" for a while, and then change to teh block count. Once the block count is at the latest block (check zixx.org/explorer) you can move on to the next step.

Exit the "watch" with ctrl + c

Now you need to get the masternode genkey for the new wallets.

`./zixx-cli -datadir=/root/.zixx02 -config=/root/.zixx02/zixx.conf masternode genkey`

Save the string that it returns to notepad

Now stop the second wallet 

`./zixx-cli -datadir=/root/.zixx02 -config=/root/.zixx02/zixx.conf stop`

and edit the .conf file

`nano .zixx02/zixx.conf`

add the lines:

`masternode=1`

`masternodegenkey=[the key you just saved to notepad]`

save and exit nano.

Do this for as other masternodes as you are setting up today. **Each one needs its own unique masternode genkey**

Now the second wallet has become a "potential" masternode. 
start it with : 

`./zixxd -datadir=/root/.zixx02 -config=/root/.zixx02/zixx.conf -daemon `

and check the status of the masternode with 

`watch ./zixx-cli -datadir=/root/.zixx02 -config=/root/.zixx02/zixx.conf masternode status`

Once you see it change to "not yet activated" you can start the masternode from the controller wallet. 

After a few minutes, if everything is set up correctly, you should see the VPS change to "Masternode started", a few minutes after that it will show as enabled on the controller wallet.