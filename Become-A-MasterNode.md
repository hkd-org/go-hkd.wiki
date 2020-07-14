## 1.Prepare a Linux and launch geth:

```
git clone https://github.com/hkd-org/go-hkd
```

you have to wait until “ checking out files: 100%(xx/xx), done”appears, and then input below command:

```
cd go-etherzero

make geth
```

Wait for another 30sec, until” Run “/root/go-hkd/build/bid/geth” to launch geth” turn up, Hkdchain Geth is successful installed.

Continue to input below command:

```
nohup /root/go-etherzero/build/bin/geth --syncmode full --masternode &
```

wait until “ nohup: ignoring input and appending output to ‘nohup.out’ turns up, it means it’s successfully launched but if you want to check whether it’s launched successfully, please input below command:

```
ps -axu | grep geth
```

If two line of code start with “root xxx”, it means successful launch.

## 2.Get masternode data

By getting access to Hkdchain Console, we are easily getting more know the detailed data of Hkdchain Masternode, please input below command:

```
/root/go-etherzero/build/bin/geth attach
```

Please wait until “ welcome to the Geth Javascript console”, it’s accessed successfully, and then input below code to check masternode data.

```
masternode.data
```

Copy console output

> If you are the first time to get access to the console and it’s not a masternode owner, you must copy the masternode data in green shown below and paste in your word file.

## 3.Transfer 20,000 HKD to masternode smart contract address

* Go [HKD Online Wallet](https://wallet.hkdchain.com), you have to make sure below data is accurate.

**Address:** 0x000000000000000000000000000000000000000a

**Amount:** 20,000

**Gas Limit:** 2,700,000

**Data:** it’s the masternode data

After confirming the correctness, send the transaction.

* Set up Masternode mining Mode

First get access to Etherzero Geth and go into Console, and then input below command:

```
/root/go-etherzero/build/bin/geth attach
```

* Set up Mining address. Here please replace your own ETZ address in below command:

```
miner.setEtherbase("0xFc6d39f08ff0850a84cb1B5fa34598798Cab76")
```

* Start to Masternode Mining to get profit everyday. Input below command:

```
miner.start();
```

* Check your Geth Blance. Input below command:

```
eth.getBalance("0xFc6d39f08ff0850a84cb1B5fa34598798Cab76")
```