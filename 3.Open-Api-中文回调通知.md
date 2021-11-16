**描述：**
提供API服务时，为了保证使用API调用的内容安全，及对接方业务需要使用或集成相关数据，可以配置回调地址。

每个钱包可以添加一套回调地址/类型，填写回调地址，回调地址必须以https:// 开头的域名地址，不支持自定义端口。

# 回调地址使用流程
1. 在平台-API管理>API回调中设置回调地址且验证，详情可见配置说明
1. 为了数据安全性，请求过程依旧采用签名机制，详情可见签名算法-RSA
1. OpenApi推送数据，详情可见使用说明及参数说明

# 配置说明
平台操作界面
[![20211116162337.png](https://i.postimg.cc/X7ZL2nzR/20211116162337.png)](https://postimg.cc/vcs5TwMh)


**界面必要说明**

**invault Key**：平台提供的公钥，用于验签

**invault Ip**：平台请求回调地址时的ip地址，使用方可以依据ip设置自己IP安全名单



**回调类型**：根据业务不同，平台目前提供三种类型操作

1.提币确认：为了安全，再次确认提币订单属于使用方系统

2.Hash回填：通知使用方订单的hash值

3.交易通知：当前交易操作的结果告知( 当提现/充值交易成功和发生回滚时，发送该通知。)



**注意事项**：

1.添加回调地址后，状态为未开启的状态，需要点击验证，进入页面对回调地址进行验证，校验通过后状态开启。

2.验证回调地址会根据创建回调类型选择不同的传参，因此使用方接收时body默认传入JSON格式字符串。

3.平台验证回调时候，需要接受到正确的返回参数，具体可以查看参数说明


# 参数说明
## 提币确认
**描述**：当有提现请求时，将向您的回调地址请求确认，返回指定结果才继 续提现交易。

如果没有收到明确返回，我们将重复给您推送，达到一定次数后，推送失败，

该提现交易状态将处于“等待二次确认回调”状态，

您可以在Invault服务WEB端的API管理>AP回调>API回调记录里找到该条记录点击重新推送或者联系Invault客服。

为了您的安全起见，我们推荐您设置此回调 URL

添加的回调 URL 应该是一台与存储 API Key 私钥隔离的服务器（防止其中一台服务器被攻破的单点风险），比如隔离的风控引擎服务等；

### 请求参数
|名称|类型|描述|
|--|--|--|
|externalOrderId  |String  |托管平台交易唯一ID  |
|assetCode  |String  |资产简称  |
|coinCode|String  |币种简称  |
|createTime|Long  |创建时间  |
|memo|String  |对于部分memo或tag币种, 返回memo或tag字符串  |
|orderAmount|String  |订单金额数值 （链上精度）  |
|orderNumber|String  |订单编号  |
|orderStatus|enum |业务交易状态：-1-Pending review 0-In progress 1-Success 2-Failed  |
|orderType|enum |业务交易类型：deposit-充值订单 withdraw-提币订单  |
|spaceNo|String  |钱包编号  |
|toAddress|String  |充值目标地址（转入地址）  |

### 请求参数样例
```json
{
	"assetCode": "ETH",
	"coinCode": "ETH",
	"createTime": 1634626127000,
	"externalOrderId": "LXT123",
	"memo": "ee",
	"orderAmount": 0.000400000000000000,
	"orderNumber": "O1450353213868867584",
	"orderStatus": -1,
	"orderType": "withdraw",
	"spaceNo": "SP1450305044011286528",
	"toAddress": "0x9DEE6f0F707e4196Ff1353072382f2db5268D767"
}
```

## Hash回填
**描述**：当提现交易广播到链上后会有一个Hash值回填。

如果连续广播3次后广播失败了，但是被打包到链上，在订单成功后，

同步链上数据订单哈希依旧需要回调通知hash回填。

### 请求参数
|名称|类型|描述|
|--|--|--|
|externalOrderId  |String  |托管平台交易唯一ID  |
|transactionHash  |String  |交易哈希  |
|transactionIndex  |String  |偏移  |
|fromAddress  |String  |来源地址  |

### 请求参数样例
```json
{
	"amount": 0.000300000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x1da7ebb2e6fc1944ee2d1eca06828380ba69faf5a5da2d7bff8da8910626e158",
	"blockHeight": 11258060,
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"createTime": 1634626127000,
	"createUser": "1a470c5cc8dd405f95dd6b674c8d3660",
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"del": false,
	"externalOrderId": "LXT123",
	"feeCoin": "ETH",
	"id": 232,
	"memo": "ee",
	"operMemo": "System automatic approval",
	"operStatus": 2,
	"operTime": 1634628246000,
	"operUserNo": "Admin",
	"orderAmount": 0.000400000000000000,
	"orderFee": 0.000100000000000000,
	"orderNumber": "O1450353213868867584",
	"orderStatus": 1,
	"orderTime": 1634626127097,
	"orderType": "withdraw",
	"spaceNo": "SP1450305044011286528",
	"toAddress": "0x9DEE6f0F707e4196Ff1353072382f2db5268D767",
	"tradeType": "default_trade",
	"transactionFee": 0.000235300000000000,
	"transactionHash": "0x9d62e24e447a46ccd66e21780f3033d3b5e36eb490265aff04d870f2f43abff3",
	"transactionIndex": 15,
	"transactionStatus": 10,
	"updateTime": 1634628261000
}
```

## 交易通知
### 提币最终通知
**描述**：对于提币交易成功的消息，IV系统推送采用至少成功一次的策略,

推送提币订单包括链上订单和内部订单。当对接方收到IV系统 的通知之后, 

需要根据里面具体的 Id 字段调用 IV交易查询接口, 才能够确认交易的正确性，不能仅依靠通知接口入账出账。

#### 请求参数
|名称|类型|描述|
|--|--|--|
|custodyOrderId  |String  |托管平台交易唯一ID  |
|coinCode   |String  |币种简称  |
|coinName   |String  |币种名称  |
|assetCode    |String  |币种简称  |
|coinCode   |String  |资产简称  |
|toAddress   |String  |充值目标地址（转入地址）  |
|addressSourceType   |String  |来源地址类型（链上；内部）  |
|memo   |String  |对于部分memo或tag币种, 返回memo或tag字符串  |
|orderType   |enum |业务交易类型：deposit-充值订单，withdraw-提币订单  |
|orderStatus   |enum  |业务交易状态：-1-Pending review，0-In progress，1-Success，2-Failed  |
|orderTimestamp   |String  |交易创建时间   （订单时间）日期格式  |
|endTime   |Long |交易结束时间戳（毫秒）  |
|amount   |String  |提币金额数值 （实际）  |
|orderAmount   |String  |订单金额  |
|feeCoin   |String  |手续费币种  |
|orderFee   |String  |手续费金额  |
|transactionHash   |String  |交易哈希  |
|blockHeight   |String  |区块高度  |
|blockHash   |String  |区块哈希  |
|chainCoin   |String  |链币种  |
|tokenAddress   |String  |子币种  |
|timeStamp   |Long |链上时间戳  |
|transactionStatus   |Integer  |链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中  |
|transactionIndex   |String  |交易索引  |
|fromAddress   |String  |来源地址  |


#### 请求参数样例

```json
{
	"amount": 0.009900000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x8aa7dab8959cf28a574b15c00412a4a931b06e070f15356a6d56cf5fc28f737d",
	"blockHeight": 11258093,
	"coinCode": "ETH",
	"companyUuid": "6b26671f089b422db88b6da1e7ce3f69",
	"createTime": 1634629466000,
	"createUser": "c0ef7dea47724f1ebeb1a89820083ba1",
	"customerUuid": "c0ef7dea47724f1ebeb1a89820083ba1",
	"del": false,
	"feeCoin": "ETH",
	"fromAddress": "0xfb91a25e3bc90e1ec15e919c3e2a6a06aff2b1ed",
	"id": 234,
	"memo": "",
	"operMemo": "System automatic approval",
	"operStatus": 2,
	"operTime": 1634629506000,
	"operUserNo": "Admin",
	"orderAmount": 0.010000000000000000,
	"orderFee": 0.000100000000000000,
	"orderNumber": "O1450367218171772928",
	"orderStatus": 1,
	"orderTime": 1634629465989,
	"orderType": "withdraw",
	"spaceNo": "SP1450353836207112192",
	"toAddress": "0x868d16B704D30713B521C0dA9165AAC0910Ea420",
	"tradeType": "default_trade",
	"transactionFee": 0.000241280000000000,
	"transactionHash": "0x9d62e24e447a46ccd66e21780f3033d3b5e36eb490265aff04d870f2f43abff3",
	"transactionIndex": 16,
	"transactionStatus": 1,
	"updateTime": 1634629542000
}
```

### 提币回滚通知
**描述**：当提币订单成功后出现回滚，IV系统会将订单的业务状态和链上状态推送给对接方，

当回滚订单状态人工处理好后也重新推送给对接方。对接方收到回滚订单通知后需要进行处理

#### 请求参数
|名称|类型|描述|
|--|--|--|
|custodyOrderId  |String  |托管平台交易唯一ID  |
|coinCode   |String  |币种简称  |
|coinName   |String  |币种名称  |
|assetCode    |String  |币种简称  |
|coinCode   |String  |资产简称  |
|toAddress   |String  |充值目标地址（转入地址）  |
|addressSourceType   |String  |来源地址类型（链上；内部）  |
|memo   |String  |对于部分memo或tag币种, 返回memo或tag字符串  |
|orderType   |enum |业务交易类型：deposit-充值订单，withdraw-提币订单  |
|orderStatus   |enum  |业务交易状态：-1-Pending review，0-In progress，1-Success，2-Failed  |
|orderTimestamp   |String  |交易创建时间   （订单时间）日期格式  |
|endTime   |Long |交易结束时间戳（毫秒）  |
|amount   |String  |提币金额数值 （实际）  |
|orderAmount   |String  |订单金额  |
|feeCoin   |String  |手续费币种  |
|orderFee   |String  |手续费金额  |
|transactionHash   |String  |交易哈希  |
|blockHeight   |String  |区块高度  |
|blockHash   |String  |区块哈希  |
|chainCoin   |String  |链币种  |
|tokenAddress   |String  |子币种  |
|timeStamp   |Long |链上时间戳  |
|transactionStatus   |Integer  |链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中  |
|transactionIndex   |String  |交易索引  |
|fromAddress   |String  |来源地址  |

#### 请求参数样例
```json
{
	"amount": 0.000300000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x1da7ebb2e6fc1944ee2d1eca06828380ba69faf5a5da2d7bff8da8910626e158",
	"blockHeight": 11258060,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"createTime": 1634626127000,
	"createUser": "1a470c5cc8dd405f95dd6b674c8d3660",
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"del": false,
	"externalOrderId": "LXT123",
	"feeCoin": "ETH",
	"fromAddress": "0xfb91a25e3bc90e1ec15e919c3e2a6a06aff2b1ed",
	"id": 232,
	"memo": "ee",
	"operMemo": "区块回滚导致需要人工处理",
	"operStatus": 4,
	"operTime": 1634628246000,
	"operUserNo": "Admin",
	"orderAmount": 0.000400000000000000,
	"orderFee": 0.000100000000000000,
	"orderNumber": "O1450353213868867584",
	"orderStatus": 1,
	"orderTime": 1634626127097,
	"orderType": "withdraw",
	"spaceNo": "SP1450305044011286528",
	"toAddress": "0x9DEE6f0F707e4196Ff1353072382f2db5268D767",
	"tradeType": "default_trade",
	"transactionFee": 0.000235300000000000,
	"transactionHash": "0xc92b32d7914e0bd24cc01c94c3d76b5fb285ecd57222c830d1a70efd53559ad6",
	"transactionIndex": 15,
	"transactionStatus": -1/0/1/2,
	"updateTime": 1634633173000
}
```

### 充值最终通知
描述：对于充值交易成功的消息，IV系统推送采用至少成功一次的策略,推送充值订单包括链上订单和内部订单。

当对接方收到IV系统 的通知之后, 需要根据里面具体的 Id 字段调用 IV交易查询接口, 才能够确认交易的正确性，不能仅依靠通知接口入账出账。

#### 请求参数
|名称|类型|描述|
|--|--|--|
|custodyOrderId  |String  |托管平台交易唯一ID  |
|coinCode   |String  |币种简称  |
|coinName   |String  |币种名称  |
|assetCode    |String  |币种简称  |
|coinCode   |String  |资产简称  |
|toAddress   |String  |充值目标地址（转入地址）  |
|addressSourceType   |String  |来源地址类型（链上；内部）  |
|memo   |String  |对于部分memo或tag币种, 返回memo或tag字符串  |
|orderType   |enum |业务交易类型：deposit-充值订单，withdraw-提币订单  |
|orderStatus   |enum  |业务交易状态：-1-Pending review，0-In progress，1-Success，2-Failed  |
|orderTimestamp   |String  |交易创建时间   （订单时间）日期格式  |
|endTime   |Long |交易结束时间戳（毫秒）  |
|amount   |String  |提币金额数值 （实际）  |
|orderAmount   |String  |订单金额  |
|feeCoin   |String  |手续费币种  |
|orderFee   |String  |手续费金额  |
|transactionHash   |String  |交易哈希  |
|blockHeight   |String  |区块高度  |
|blockHash   |String  |区块哈希  |
|chainCoin   |String  |链币种  |
|tokenAddress   |String  |子币种  |
|timeStamp   |Long |链上时间戳  |
|transactionStatus   |Integer  |链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中  |
|transactionIndex   |String  |交易索引  |
|fromAddress   |String  |来源地址  |

#### 请求参数样例
```json
{
	"amount": 0.001000000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x787ceb7fdbf560302b61a9e941c5ac6dbbb8defa6898fd8f6ef63da0474fbb8d",
	"blockHeight": 11258273,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"createTime": 1634634112000,
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"del": false,
	"entryStatus": 1,
	"fromAddress": "0x1aad273b323cd917128063b0e7a095cf578e65e8",
	"id": 104,
	"operStatus": 0,
	"orderNumber": "O1450386780896362496",
	"orderStatus": 1,
	"orderTime": 1634634563327,
	"orderType": "deposit",
	"spaceNo": "SP1450344270211842048",
	"toAddress": "0x5103b0c02dc6e910719cf2a50919e23cadbacacd",
	"tokenAddress": "-",
	"tradeType": "default_trade",
	"transactionFee": 0.000072750000000000,
	"transactionHash": "0x1ff6569e4a3a9a39b720758e4901426298ab580d11a3867c361d78b900b50501",
	"transactionIndex": 7,
	"transactionStatus": 1,
	"transactionType": "deposit",
	"transferType": "transfer_out",
	"updateTime": 1634636452000
}
```

### 充值回滚通知
描述：当充值订单成功后出现回滚，IV系统会将订单的业务状态和链上状态推送给对接方，

当回滚订单状态人工处理好后也重新推送给对接方。对接方收到回滚订单通知后需要进行处理

#### 请求参数
|名称|类型|描述|
|--|--|--|
|custodyOrderId  |String  |托管平台交易唯一ID  |
|coinCode   |String  |币种简称  |
|coinName   |String  |币种名称  |
|assetCode    |String  |币种简称  |
|coinCode   |String  |资产简称  |
|toAddress   |String  |充值目标地址（转入地址）  |
|addressSourceType   |String  |来源地址类型（链上；内部）  |
|memo   |String  |对于部分memo或tag币种, 返回memo或tag字符串  |
|orderType   |enum |业务交易类型：deposit-充值订单，withdraw-提币订单  |
|orderStatus   |enum  |业务交易状态：-1-Pending review，0-In progress，1-Success，2-Failed  |
|orderTimestamp   |String  |交易创建时间   （订单时间）日期格式  |
|endTime   |Long |交易结束时间戳（毫秒）  |
|amount   |String  |提币金额数值 （实际）  |
|orderAmount   |String  |订单金额  |
|feeCoin   |String  |手续费币种  |
|orderFee   |String  |手续费金额  |
|transactionHash   |String  |交易哈希  |
|blockHeight   |String  |区块高度  |
|blockHash   |String  |区块哈希  |
|chainCoin   |String  |链币种  |
|tokenAddress   |String  |子币种  |
|timeStamp   |Long |链上时间戳  |
|transactionStatus   |Integer  |链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中  |
|transactionIndex   |String  |交易索引  |
|fromAddress   |String  |来源地址  |

#### 请求参数样例
```json
{
	"amount": 1.000000000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x174af6b12a8d9e041914102751c27e3dd6d7d43b9dd7ebb55adbc481354d7b11",
	"blockHeight": 13189073,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "6cfc18d2262f4b08aa413bcc92074a37",
	"createTime": 1628599233000,
	"customerUuid": "c3c43604b67c4395bbf948a9dd2aaf5b",
	"del": false,
	"entryStatus": 0,
	"fromAddress": "0x4734537B23F023ccacCe02972084dc0102183834",
	"id": 7,
	"memo": "memo-test",
	"operMemo": "",
	"operStatus": 4,
	"operUserNo": "admin",
	"orderNumber": "O1425074584968757248",
	"orderStatus": 1,
	"orderTime": 1234567890123,
	"orderType": "deposit",
	"spaceNo": "A2w1",
	"toAddress": "0x4734537B23F023ccacCe02972084dc0102183834",
	"tokenAddress": "address-test",
	"tradeType": "default_trade",
	"transactionFee": 0E-18,
	"transactionHash": "0x636d54821f9ef6e4332d6d23a6a4f8105aa03c952f645524d5321daafea49556",
	"transactionIndex": 19,
	"transactionStatus": 2,
	"transactionType": "deposit",
	"transferType": "transfer_out",
	"updateTime": 1632555476000
}
```

### 充值未确认通知
描述：对于交易进行中的消息，IV系统只会推送一次，不会依赖对接方返回结果重复推送。

获取交易成功前的中间状态（确认数变化），您可以在 https://shimo.im/docs/qXDppDpqvTC9PYgX#anchor-Ad9P 获取区块高度接口请求。

#### 请求参数
|名称|类型|描述|
|--|--|--|
|custodyOrderId  |String  |托管平台交易唯一ID  |
|coinCode   |String  |币种简称  |
|coinName   |String  |币种名称  |
|assetCode    |String  |币种简称  |
|coinCode   |String  |资产简称  |
|toAddress   |String  |充值目标地址（转入地址）  |
|addressSourceType   |String  |来源地址类型（链上；内部）  |
|memo   |String  |对于部分memo或tag币种, 返回memo或tag字符串  |
|orderType   |enum |业务交易类型：deposit-充值订单，withdraw-提币订单  |
|orderStatus   |enum  |业务交易状态：-1-Pending review，0-In progress，1-Success，2-Failed  |
|orderTimestamp   |String  |交易创建时间   （订单时间）日期格式  |
|endTime   |Long |交易结束时间戳（毫秒）  |
|amount   |String  |提币金额数值 （实际）  |
|orderAmount   |String  |订单金额  |
|feeCoin   |String  |手续费币种  |
|orderFee   |String  |手续费金额  |
|transactionHash   |String  |交易哈希  |
|blockHeight   |String  |区块高度  |
|blockHash   |String  |区块哈希  |
|chainCoin   |String  |链币种  |
|tokenAddress   |String  |子币种  |
|timeStamp   |Long |链上时间戳  |
|transactionStatus   |Integer  |链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中  |
|transactionIndex   |String  |交易索引  |
|fromAddress   |String  |来源地址  |

#### 请求参数样例
```json
{
	"amount": 0.001000000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x787ceb7fdbf560302b61a9e941c5ac6dbbb8defa6898fd8f6ef63da0474fbb8d",
	"blockHeight": 11258273,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"entryStatus": 0,
	"fromAddress": "0x1aad273b323cd917128063b0e7a095cf578e65e8",
	"id": 104,
	"operStatus": 0,
	"orderNumber": "O1450386780896362496",
	"orderStatus": 0,
	"orderTime": 1634634563327,
	"orderType": "deposit",
	"spaceNo": "SP1450344270211842048",
	"toAddress": "0x5103b0c02dc6e910719cf2a50919e23cadbacacd",
	"tokenAddress": "-",
	"tradeType": "default_trade",
	"transactionFee": 0.000072750000000000,
	"transactionHash": "0x1ff6569e4a3a9a39b720758e4901426298ab580d11a3867c361d78b900b50501",
	"transactionIndex": 7,
	"transactionStatus": 1,
	"transactionType": "deposit"
}
```

### 请求返回结果
**网络通讯成功标识- 200**
其余均为失败

**业务成功标识**
|名称|类型|描述|
|--|--|--|
|result  |String  |返回成功  |

```
{
    "result": "success"
}
```

**业务失败标识**
|名称|类型|描述|
|--|--|--|
|error |String  |返回失败  |
|message |String  |失败原因  |

```
{
    "error":"fail",
    "message":"fail messag"
}
```

### 使用示例
目前平台仅支持POST方法访问,我们以JAVA代码为示例

```
@RestController
@RequestMapping("open")
public class OpenBackControlle {
    // 假设平台生成公钥如下
    public static final String PUBLICKEY = "MIIBIjANBgkqhkiG9w0BA.......";
    
    @PostMapping("/test")
    public void message(@RequestHeader String timeStamp,@RequestHeader String sign,@RequestBody String message){
        // 验证签名--timeStamp：时间戳，sing为签名，message：json字符串
        Boolean result = SignUtils.verifySign(message,sign,PUBLICKEY);
        System.out.println("验签结果:"+result);
        // 下面执行业务逻辑即可
    }
}
```

2.根据上方示例可得访问的路劲：https：//域名/open/test
将其放入回调请求地址即可



