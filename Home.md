# ANT测试网部署文档
**本文档流程有点复杂，需要沉下心，按照步骤一步一步完成，方可赚钱**
## 下载二进制软件包
#### Windows  
#### 1. 打开cmd，初始化，命令：ant.exe init（软件默认安装在C盘用户目录下，如需自定义安装目录 set ANT_PATH=自定义路径）
 ```
C:\Users\ASUS>C:\Users\ASUS\Desktop\ANT文档\ant.exe init
generating ED25519 keypair...done
peer identity: 12D3KooWP9Wv5oF4B2hxxMZiDQKfgpKbBKFqAwwAouBemRFSd4Fc
initializing IPFS node at C:\Users\ASUS\.ant
Error: ipfs configuration file already exists!
Reinitializing would overwrite your keys.
 ```
#### 2. 启动软件：命令：ant.exe daemon 找到钱包地址 address
```
C:\Users\ASUS>C:\Users\ASUS\Desktop\ANT文档\ant.exe daemon
Initializing daemon...
go-ipfs version: 0.1.0
Repo version: 11
System version: amd64/windows
Golang version: go1.17
2021-11-04T14:18:15.425+0800    [34mINFO[0m   chain   chain/chain.go:72       eth address: 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89
2021-11-04T14:18:15.967+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:19.322+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:22.688+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:26.053+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:29.414+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:32.784+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:36.146+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:39.508+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:42.872+0800    [33mWARN[0m   chain   go-log@v1.0.5/log.go:180        cannot continue until there is sufficient BNB (for Gas) available on 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89: (0  150000000000000)
2021-11-04T14:18:45.651+0800    [31mERROR[0m  cmd/ipfs        ant/daemon.go:400       error from node construction: could not build arguments for function "reflect".makeFuncStub (C:/Program Files/Go/src/reflect/asm_amd64.s:30): failed to build *mineservice.MineService: received non-nil error from function "github.com/ipfs/go-ipfs/core/node".NewMineService (D:/ant_node/ant/core/node/mine.go:67): insufficient BNB for deploy chequebook contract

Error: could not build arguments for function "reflect".makeFuncStub (C:/Program Files/Go/src/reflect/asm_amd64.s:30): failed to build *mineservice.MineService: received non-nil error from function "github.com/ipfs/go-ipfs/core/node".NewMineService (D:/ant_node/ant/core/node/mine.go:67): insufficient BNB for deploy chequebook contract
```
#### 3. 导出address的key  命令 ant.exe wallet export 钱包地址 address
```
C:\Users\ASUS>C:\Users\ASUS\Desktop\ANT文档\ant.exe wallet export 0xF7D00Fefe5F994751ea7710c2295ead07C35Ff89
04bc8eec3611956b42bfc2cffdbfef90dc430bd9b3d807741edb45184aa31c8f
```
#### 4. 打开浏览器，把钱包导入小狐狸（自行百度）
![钱包](https://github.com/antnest-network/antdoc/blob/main/1217.png)
#### 5. 在小狐狸中导入bsc测试网络
```
网络名称：BSC TestNet
RPC URL: https://data-seed-prebsc-1-s1.binance.org:8545/
链ID：97
符号：BNB
区块浏览器URL：https://testnet.bscscan.com/
```
#### 6. 在小狐狸中添加ANTZ代币地址  0x2a38a5dbbfeb0b655e5ac60dcab5ceb1435538ac
![地址](https://github.com/antnest-network/antdoc/blob/main/2.png)
#### 7. 领取BSC测试网测试币   https://testnet.binance.org/faucet-smart
![测试币地址](https://github.com/antnest-network/antdoc/blob/main/3.png)
#### 8. 去Pancake兑换ANTZ 测试币  https://pancake.kiemtienonline360.com/#/swap (启动节点需要钱包地址里有至少0.1个bnb和10个ANTZ代币)
![兑换地址](https://github.com/antnest-network/antdoc/blob/main/4.png)
#### 9. 回到cmd 重新启动节点  ant.exe daemon

### 10. 备注：如需了解更多ant.exe cli 指令 ant.exe -h 查看
```
C:\Users\ASUS>C:\Users\ASUS\Desktop\ANT文档\ant.exe -h
USAGE
  ant  - Global p2p merkle-dag filesystem.

  ant [--config=<config> | -c] [--debug | -D] [--help] [-h] [--api=<api>] [--offline] [--cid-base=<base>] [--upgrade-cidv0-in-output] [--encoding=<encoding> | --enc] [--timeout=<timeout>] <command> ...

SUBCOMMANDS
  BASIC COMMANDS
    init          Initialize local ANT configuration

  ADVANCED COMMANDS
    daemon        Start a long-running daemon process

  NETWORK COMMANDS
    id            Show info about ANT peers
    bootstrap     Add or remove bootstrap peers
    swarm         Manage connections to the p2p network
    ping          Measure the latency of a connection

  TOOL COMMANDS
    version       Show ANT version information
    commands      List all available commands
    log           Manage and show logs of running daemon

  MINING COMMANDS
    cheque        Interact with cheques
    wallet        Interact with the wallet

  Use 'ant <command> --help' to learn more about each command.

  ant uses a repository in the local file system. By default, the repo is
  located at ~/.ant. To change the repo location, set the $ANT_PATH
  environment variable:

    export ANT_PATH=/path/to/antrepo

  EXIT STATUS

  The CLI will exit with one of the following values:

  0     Successful execution.
  1     Failed executions.
```


