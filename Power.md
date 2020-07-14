## 一、简述

Power为hkdchain原生代币，PoS机制发行，不可交易，仅用于hkdchain交易时的Gas消耗。所有余额大于或等于0.01hkd的账号，都会随着区块的增长持续产出Power，直到达到Power上限。

console下查询自己的可用Power：

```eth.getPower("your address")```

```web3.fromWei(eth.getPower("your address"), "ether")```

## 二、Power的两个属性

1、上限值Max (由hkd余额决定上限)

2、每个区块产出的速度Speed (由hkd余额决定速度)

## 三、Power的实现原理

**1、一个账户的Power**  

Power = Min(PowerMax, BlockGap * PowerSpeed)  
BlockGap = 当前区块高度 - 上一笔交易区块高度  

**2、一笔交易消耗的Power**  

PowerSpend = Gas * GasPrice  
例如一笔普通转账的Gas为21000，GasPrice为18Gwei  
18Gwei = 0.000,000,018 ether  
一笔普通转账需要power = 21000 * 0.000000018 = 0.000378 ether  

**3、一个账户的Power上限值**  

PowerMaxPowerMax = (Math.exp(-1/(x*50)*10000)*10000000+200000)*0.000000018 

![image](https://gblobscdn.gitbook.com/assets%2F-LP94keYaE-d-gp2r4-_%2F-LP9GJ_SIwEvql4BW7UH%2F-LP9H-VCU2xdEWU8ACQB%2F%E6%88%AA%E5%9B%BE%20(1).png?alt=media&token=f63d09f7-0186-49bf-bfde-fdabf635d0ee)

例如一个有0.01hkd余额的账户，PowerMax为0.0036 ether

假设GasPrice设置为18Gwei（即0.000000018 ether），
这个0.01hkd余额的账户单笔交易最大可设置Gas = 0.0036 / 0.000000018 = 200000

GasPrice为18Gwei的情况下，这个账户不能发送gas超过20万的交易

假设GasPrice设置为36Gwei（即0.000000036 ether），
这个0.01hkd余额的账户单笔交易最大可设置Gas = 0.0036 / 0.000000036 = 100000

GasPrice为36Gwei的情况下，这个账户不能发送gas超过10万的交易
 

**4、一个账户的Power恢复速度PowerSpeed**  

PowerSpeed = (Math.exp(-1/(x*2)*1000)*200000+1000)*0.000000018  

![image](https://gblobscdn.gitbook.com/assets%2F-LP94keYaE-d-gp2r4-_%2F-LP9GJ_SIwEvql4BW7UH%2F-LP9H3VmK9W34Un0Ec-n%2F%E6%88%AA%E5%9B%BE%20(2).png?alt=media&token=c5da76f7-724a-47ac-a784-69bfcdee5199)

例如一个余额为0的账户，在区块高度100时收到了0.01hkd

这个账户的在区块高度101时的Power = (101 - 100) * 0.000018 = 0.000018

这个账户的在区块高度102时的Power = (102 - 100) * 0.000018 = 0.000036

这个账户的在区块高度201时的Power = (201 - 100) * 0.000018 = 0.0018

这个账户的在区块高度301时的Power = (301 - 100) * 0.000018 = 0.0036

这个账户的在区块高度401时的Power = (401 - 100) * 0.000018 = 0.0036 （不会再继续增长）


## 四、Balance-Power对照表
![image](https://gblobscdn.gitbook.com/assets%2F-LP94keYaE-d-gp2r4-_%2F-LP9GJ_SIwEvql4BW7UH%2F-LP9HADdJJkI6Wp2ZEDM%2F%E6%88%AA%E5%9B%BE%20(4).png?alt=media&token=976fd6b7-d02e-4095-ac86-8cd7b8787dca)