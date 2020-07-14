## 一、简述

Power为hkdchain原生代币，PoS机制发行，不可交易，仅用于hkdchain交易时的Gas消耗。所有余额大于或等于0.01hkd的账号，都会随着区块的增长持续产出Power，直到达到Power上限。

console下查询自己的可用Power：

```eth.getPower("your address")```

```web3.fromWei(eth.getPower("your address"), "ether")```

## 二、Power的两个属性

1、上限值Max (由etz余额决定上限)

2、每个区块产出的速度Speed (由etz余额决定速度)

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

**4、一个账户的Power恢复速度PowerSpeed**  
PowerSpeed = (Math.exp(-1/(x*2)*1000)*200000+1000)*0.000000018  

## 四、Balance-Power对照表
![image](https://gblobscdn.gitbook.com/assets%2F-LP94keYaE-d-gp2r4-_%2F-LP9GJ_SIwEvql4BW7UH%2F-LP9HADdJJkI6Wp2ZEDM%2F%E6%88%AA%E5%9B%BE%20(4).png?alt=media&token=976fd6b7-d02e-4095-ac86-8cd7b8787dca)