
> personal.newAccount()
Passphrase:
Repeat passphrase:
"0xeb697d0462f38e09ed6d6c06e93616fceb622967"


6、install cmake
https://bitshuo.com/topic/5833e6a58bf98a143753b85f

 
[root@localhost bin]#


0x7952967025cea7d28e1cf78b0f1f33f4780013a4
0x74a9cadcdded583cb3bf1ffb144b3d6c8052dda2
8、命令
查账户列表
personal.listAccounts
查余额
web3.fromWei(eth.getBalance(eth.coinbase), "ether")
解锁账户
personal.unlockAccount("0x7952967025cea7d28e1cf78b0f1f33f4780013a4", "cnepay", 900)
发送交易
eth.sendTransaction({from: '0x7952967025cea7d28e1cf78b0f1f33f4780013a4', to: '0x74a9cadcdded583cb3bf1ffb144b3d6c8052dda2 ', value: web3.toWei(1, "ether")})
查询第二个账户

web3.fromWei(eth.getBalance(eth.accounts[1]),"ether")

Contract mined! address: 0xcb86831274617b1e3b10525ac63238c26ac279fa transactionHash: 0xfde2ec3dcc3147cf2722eac15a2f5690830bfa1853e0ee8e89483d8f3ca74aaa




mac  下安装ethereum 

1、brew  tap ethereal/ethereum 
2    brew install ethereal
3 打开终端，执行以下命令，以开发方式启动geth   
geth --datadir “~/ethdev” —dev

miner.setEtherbase("0x67b5c695e4c1c1ec3287585a41b9dd68e0ca0738")



remix 安装：


git clone https://github.com/ethereum/remix-ide.git
cd remix-ide
npm install
启动：
npm run build && npm run serve

链接
geth attach                   # connect over IPC on default endpoint
geth attach ipc:/some/path    # connect over IPC on custom endpoint
geth attach http://host:8545  # connect over HTTP# # # 
