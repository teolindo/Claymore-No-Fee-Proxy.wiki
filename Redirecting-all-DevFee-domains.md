If you use ETH-fork (or -allcoins 1), you have to redirect the domain and port which are been hard-coded for DevFee mining. This tutorial is for Windows OS.

1. Redirecting the domain
Edit the host file as Administrator. C:/Windows/System32/drivers/etc/hosts

Place this at the end:

127.0.0.1 us1.ethermine.org
127.0.0.1 us2.ethermine.org
127.0.0.1 eu1.ethermine.org
127.0.0.1 eu2.ethermine.org
127.0.0.1 asia1.ethermine.org
127.0.0.1 eth-asia1.nanopool.org
127.0.0.1 eth-us-west1.nanopool.org
127.0.0.1 eth-us-east1.nanopool.org
127.0.0.1 eth-eu2.nanopool.org
127.0.0.1 eth-eu1.nanopool.org
127.0.0.1 eu1.ethpool.org
127.0.0.1 asia1.ethpool.org
127.0.0.1 us1.ethpool.org
127.0.0.1 us2.ethpool.org
127.0.0.1 eth-eu.dwarfpool.com
127.0.0.1 eth-us.dwarfpool.com
127.0.0.1 eth-us2.dwarfpool.com
127.0.0.1 eth-ru.dwarfpool.com
127.0.0.1 eth-asia.dwarfpool.com
127.0.0.1 eth-cn.dwarfpool.com
127.0.0.1 eth-cn2.dwarfpool.com
127.0.0.1 eth-sg.dwarfpool.com
127.0.0.1 eth-au.dwarfpool.com
127.0.0.1 eth-ru2.dwarfpool.com
127.0.0.1 eth-hk.dwarfpool.com
127.0.0.1 eth-br.dwarfpool.com
127.0.0.1 eth-cn.dwarfpool.com
127.0.0.1 eth-ar.dwarfpool.com
Make sure your real mining pool is not listed in this file!

2. Redirecting the ports
Open CMD and execute

netsh interface portproxy add v4tov4 listenport=3333 listenaddress=127.0.0.1 connectport=8888 connectaddress=127.0.0.1
netsh interface portproxy add v4tov4 listenport=9999 listenaddress=127.0.0.1 connectport=8888 connectaddress=127.0.0.1
netsh interface portproxy add v4tov4 listenport=4444 listenaddress=127.0.0.1 connectport=8888 connectaddress=127.0.0.1