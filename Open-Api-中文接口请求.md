# 协议规则
|||
|--|--|
|传输方式|为保证交易安全性，采用HTTPS传输  |
|提交方式|采用POST方法提交  |
|数据格式|提交和返回数据都为JSON格式  |
|字符编码|UTF-8字符编码  |
|签名算法|RSA，详情见签名算法  |

# 接口说明
对交易所 API申请服务说明，

为了保证安全性，因此请求参数会进行签名验证

所有请求操作均为统一请求地址和请求方式，

其中具体请求业务根据JSON-RPC规范参数中访问标识，method参数来区分。

我们已经在SDK中提供丰富的实现方法，但也允许您按照规范自定义开发。

## 请求地址

{env}:域名地址

测试环境：https://api.invault.space/open/api/v1

生产环境：{env}/open/api/v1

# sdk使用说明

我们需要您在OpenEntity实体类中添加好对应参数后才可正常使用

需要数据如下：

1.privateKey - 生成的私钥

2.keyStr - 平台返回绑定

3.URL - 请求地址

准备就绪后：

下方所有的接口实现，均在example包中有具体方法使用，请仔细阅读


## 请求方式
POST

## 请求参数
**Header参数**
|参数名称|参数类型|是否必填|说明|
|--|--|--|--|
|timeStamp  |String  |是  |时间戳(毫秒) |
|keyStr  |String  |是  |密钥字符串（平台绑定返回 |
|sign  |String  |是  |签名（详情见签名算法） |

**Body参数**
|参数名称|参数类型|是否必填|说明|
|--|--|--|--|
|jsonrpc  |String  |Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |Y  |要调用方法名称的字符串， |
|id |String  |Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

## keyStr详情说明
keyStr为在应用平台中API管理中，将生成的公钥key绑定至对应钱包账号时

平台会产生API Key ID 用于接口请求时候keyStr

## 返回参数
|名称|类型|描述|
|--|--|--|
|jsonrpc |String  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0  |
|method |String  |要调用方法名称的字符串  |
|id |String  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。  |
|result |JSONObject |调用方法成功后返回的json  |
|error |JSONObject |调用方法失败后的提示信息  |

**成功示例**：
```json
{
    "jsonrpc": "2.0",
    "method": "queryAllAddress",
    "result": {
        "name": "小明"
    },
    "id": 5136,
    "error": null
}
```

**失败示例**：
```json
{
    "jsonrpc": "2.0",
    "method": "queryAllAddress",
    "result": null,
    "id": 2053,
    "error": {
        "code": "02012",
        "message": "币种参数不允许为空"
    }
}
```
## 请求示例

**示例图**：
![](https://uploader.shimo.im/f/rRKwwiQajpcYTKte.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzUzMjY5MTksImciOiJxWERwcERwcXZUQzlQWWdYIiwiaWF0IjoxNjM1MzI2NjE5LCJ1c2VySWQiOjcwNjg4NDI1fQ.vhvi12LTr9hRu1vBJFb8DenzYmLQQoe97raENe3LUsA)

body参数

```json
{
    "id": 6191,
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "params": {}
}
```


# 接口详情说明
## 资产&地址
### 查询钱包下资产列表(queryAssets)
#### 请求参数

|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

#### 请求参数样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "id": "1",
    "params": {
    }
}
```

#### 响应结果
|属性|类型|描述|
|--|--|--|
|assetList |String  |参数集合  |
|status |String  |状态：0:正常 1:冻结  |

**assetList详细说明**:
|属性|类型|描述|
|--|--|--|
|assetCode|String  |资产简称（唯一）  |
|fullLogoUrl |String  |图标  |
|assetName |String  |资产名称  |
|canDeposit |bool |充值状态：true-开启，false-关闭  |
|canWithdraw |bool |提现状态：true-开启，false-关闭  |
|amountUsable |String  |资产可用余额  |
|amountFrozen |String  |资产冻结余额  |
|amountAll |String  |资产总余额  |

#### 响应结果样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "result": {
        "status": 0,
        "assetList": [
            {
                "assetCode": "CLV",
                "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/86.png",
                "assetName": "CLV",
                "canDeposit": true,
                "canWithdraw": true,
                "amountUsable": "65.068000000000000000",
                "amountFrozen": "0",
                "amountAll": "65.068000000000000000"
            },
            {
                "assetCode": "BNB",
                "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
                "assetName": "BNB",
                "canDeposit": false,
                "canWithdraw": false,
                "amountUsable": "31.068000000000000000",
                "amountFrozen": "21.068000000000000000",
                "amountAll": "52.136000000000000000"
            }
        ]
    },
    "id": 7030,
    "error": null
}
```

### 查询钱包下指定资产详情(queryAssetByCode)
#### 请求参数

|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

**params参数详情**

|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|assetCode   |String  |32|Y  |资产简称 |

#### 请求参数样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryAssetByCode",
    "id": 1,
    "params": {
          "assetCode":"BNB"
    }
}
```

#### 响应结果
|属性|类型|描述|
|--|--|--|
|assetCode|String  |资产简称（唯一）  |
|fullLogoUrl |String  |图标  |
|assetName |String  |资产名称  |
|canDeposit |bool |充值状态：true-开启，false-关闭  |
|canWithdraw |bool |提现状态：true-开启，false-关闭  |
|amountUsable |String  |资产可用余额  |
|amountFrozen |String  |资产冻结余额  |
|amountAll |String  |资产总余额  |
|coinList |String  |集合参数  |

**coinList参数说明**
|属性|类型|描述|
|--|--|--|
|network |String  |主网类型:OMNI/ERC20/TRC20/BEP20  |
|chainCoin |String  |主网币  |
|displayDecimals |Integer  |显示精度  |
|coinAlias |String   |币种别名  |
|coinCode |String   |币种简称  |
|amountUsable |String   |币种可用余额  |
|amountFrozen |String   |币种冻结余额  |
|amountAll |String   |币种冻结余额  |
|canDeposit |bool   |充值状态：true-开启，false-关闭  |
|canWithdraw |bool   |提现状态：true-开启，false-关闭  |

#### 响应结果样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryAssetByCode",
    "result": {
        "assetCode": "BNB",
        "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
        "assetName": "BNB",
        "canDeposit": false,
        "canWithdraw": false,
        "amountUsable": "31.068000000000000000",
        "amountFrozen": "21.068000000000000000",
        "amountAll": "52.136000000000000000",
        "coinList": [
            {
                "network": "BEP20",
                "chainCoin": "BSC",
                "displayDecimals": 4,
                "coinAlias": "Binance Smart Chain(BSC)",
                "coinCode": "BNB_BSC",
                "amountUsable": null,
                "amountFrozen": null,
                "amountAll": null,
                "canDeposit": false,
                "canWithdraw": false
            },
            {
                "network": "BSC",
                "chainCoin": "BSC",
                "displayDecimals": 5,
                "coinAlias": "BSC",
                "coinCode": "BSC",
                "amountUsable": "31.068000000000000000",
                "amountFrozen": "21.068000000000000000",
                "amountAll": "52.136000000000000000",
                "canDeposit": false,
                "canWithdraw": false
            }
        ]
    },
    "id": 6003,
    "error": null
}
```

### 查询钱包下币种列表(queryCoins)
#### 请求参数
|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

#### 请求参数样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryCoins",
    "id": 1,
    "params": {
    }
}
```

#### 响应结果
|属性|类型|描述|
|--|--|--|
|assetCode |String  |资产简称（唯一）  |
|fullLogoUrl |String  |图标  |
|coinCode |String  |币种简称（唯一）  |
|coinName |String  |币种名称  |
|coinAlias |String  |币种别名  |
|networkName |String  |网络名称  |
|decimals |Long  |币种精度  |
|displayDecimals |String  |展示精度  |
|canDeposit |bool  |充值状态：true-开启，false-关闭  |
|canWithdraw |bool  |提现状态：true-开启，false-关闭  |
|network |String  |主网类型:OMNI/ERC20/TRC20/BEP20  |
|chainCoin |String  |主网币  |
|feeCoin |String  |手续费币种  |
|feeBusiness |String  |业务手续费(具体数量)  |
|feeTransaction |String  |交易矿工费  |
|withdrawMin |String  |币种最小提币额  |
|depositMin |String  |币种最小充值额  |
|withdrawMax |String  |币种单笔最大提币额  |
|tokenAddress |String  |币种可能有的合约地址 (主链币为null)  |
|isToken |bool |是子币  |
|isMemo |bool |判断是否有memo  |
|memoRegex |String  |memo正则  |
|chainType |String  |共享地址链类型:（ERC20，BEP20）= ETH|
|confirmations |Long  |区块确认数  |
|amountUsable |String  |币种可用余额  |
|amountFrozen |String  |币种冻结余额  |
|amountAll |String  |币种总余额  |
|addressRegex |String  |地址正则  |
|label |String  |标签  |

#### 响应结果样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryCoins",
    "result": [
        {
            "assetCode": "CLV",
            "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/86.png",
            "coinCode": "CLV",
            "coinName": "CLV",
            "coinAlias": "CLV",
            "networkName": "",
            "decimals": 18,
            "displayDecimals": 8,
            "network": "CLV",
            "chainCoin": "CLV",
            "feeCoin": "CLV",
            "feeBusiness": "0.001000000000000000",
            "withdrawMin": 0.020000000000000000,
            "depositMin": 0.020000000000000000,
            "withdrawMax": 111111111111.000000000000000000,
            "tokenAddress": "CLV",
            "isToken": false,
            "isMemo": false,
            "memoRegex": "",
            "chainType": "CLV",
            "confirmations": null,
            "addressRegex": "^[5][a-km-zA-HJ-NP-Z1-9]{46,48}$",
            "label": "",
            "amountUsable": "65.068000000000000000",
            "amountFrozen": null,
            "amountAll": "65.068000000000000000",
            "canDeposit": true,
            "canWithdraw": true
        },
        {
            "assetCode": "BNB",
            "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
            "coinCode": "BSC",
            "coinName": "BSC",
            "coinAlias": "BSC",
            "networkName": "Binance Smart Chain(BSC)",
            "decimals": 18,
            "displayDecimals": 5,
            "network": "BSC",
            "chainCoin": "BSC",
            "feeCoin": "BSC",
            "feeBusiness": "0.010000000000000000",
            "withdrawMin": 0.020000000000000000,
            "depositMin": 0.010000000000000000,
            "withdrawMax": 100.000000000000000000,
            "tokenAddress": "",
            "isToken": false,
            "isMemo": true,
            "memoRegex": "12121222",
            "chainType": "ETH",
            "confirmations": 0.020000000000000000,
            "addressRegex": "^0x[a-fA-F0-9]{40}$",
            "label": "tag",
            "amountUsable": "31.068000000000000000",
            "amountFrozen": "21.068000000000000000",
            "amountAll": "52.136000000000000000",
            "canDeposit": false,
            "canWithdraw": false
        }
    ],
    "id": 1074,
    "error": null
}
```

### 查询钱包下指定币种详情(queryCoinByCode)
#### 请求参数
|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

**params参数详情**
|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|coinCode  |String  |32|Y  |币种简称 |

#### 请求参数样例:

```json
{
    "jsonrpc": "2.0",
    "method": "queryCoinByCode",
    "id": 1,
    "params": {
        "coinCode":"BSC"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|assetCode|String|资产简称|
|fullLogoUrl|String|图标|
|coinCode|String|币种简称（唯一）|
|coinName|String|币种名称|
|coinAlias|String|币种别名|
|networkName|String|网络名称|
|decimals|String|币种精度|
|displayDecimals|String|展示精度|
|canDeposit|bool|充值状态：true-开启，false-关闭|
|canWithdraw|bool|提现状态：true-开启，false-关闭|
|network|String|主网类型:OMNI/ERC20/TRC20/BEP20|
|chainCoin|String|主网币|
|feeCoin|String|手续费币种|
|feeBusiness|String|业务手续费(具体数量)|
|feeTransaction|String|交易矿工费|
|withdrawMin|String|币种最小提币额|
|depositMin|String|币种最小充值额|
|withdrawMax|String|币种单笔最大提币额|
|tokenAddress|String|币种可能有的合约地址 (主链币为null)|
|isToken|bool|是子币|
|isMemo|bool|判断是否有memo|
|memoRegex|String|memo正则|
|chainType|String|共享地址链类型|
|confirmations|String|区块确认数|
|amountUsable|String|币种可用余额|
|amountFrozen|String|币种冻结余额|
|amountAll|String|币种总余额|
|addressRegex|String|地址正则|
|label|String|标签|

#### 响应结果样例:

```json
{
    "jsonrpc": "2.0",
    "method": "queryCoinByCode",
    "result": {
        "assetCode": "BNB",
        "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
        "coinCode": "BSC",
        "coinName": "BSC",
        "coinAlias": "BSC",
        "networkName": "Binance Smart Chain(BSC)",
        "decimals": 18,
        "displayDecimals": 5,
        "network": "BSC",
        "chainCoin": "BSC",
        "feeCoin": "BSC",
        "feeBusiness": "0.010000000000000000",
        "withdrawMin": 0.020000000000000000,
        "depositMin": 0.010000000000000000,
        "withdrawMax": 100.000000000000000000,
        "tokenAddress": "",
        "isToken": false,
        "isMemo": true,
        "memoRegex": "12121222",
        "chainType": "ETH",
        "confirmations": 0.020000000000000000,
        "addressRegex": "^0x[a-fA-F0-9]{40}$",
        "label": "tag",
        "amountUsable": "31.068000000000000000",
        "amountFrozen": "21.068000000000000000",
        "amountAll": "52.136000000000000000",
        "canDeposit": false,
        "canWithdraw": false
    },
    "id": 8234,
    "error": null
}
```

### 查询币种地址总表(queryAddressesByCoinCode)

业务说明：根据币种，查询充值地址，根据获取时间排序，降序；

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|jsonrpc|String|32|Y|指定JSON-RPC协议版本的字符串，必须准确写为“2.0”|
|method|String|32|Y|要调用方法名称的字符串，|
|id|String|10|Y|已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。|
|params|JSONObject|    |N|调用方法所需要的结构化参数值，该成员参数可以被省略。|

 **params参数详情:**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode |String|32|Y|coin token 币种简称|
|pageNum|int|4|N|页码,默认1|
|pageSize|int|4|N|每页行数；<br>最大/默认1000|

#### 请求参数样例:
```json
{
    "id":4763,
    "jsonrpc":"2.0",
    "method":"queryAddressesByCoinCode",
    "params":{
        "coinCode":"CLV"
    }
}
```

```json
{
    "jsonrpc":"2.0",
    "method":"queryAddresssByCoinCode",
    "id":1,
    "params":{
        "coinCode":"BSC",
        "pageSize":"100",
        "pageNum":"1"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|coinCode<br>|String|币种简称（唯一）|
|addressList|JsonArray|地址列表|
|size|int|地址总数|
|total|int|总页数|
|pageNum|int|页码|
|pageSize|int|页数|

** address 对象**

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|memo|Stirng|memo 为空或者不存在是，忽略这个字段。|
|address|Stirng|地址|

#### 响应结果样例:

```json
{
    "jsonrpc": "2.0",
    "method": "queryAddressesByCoinCode",
    "result": {
        "coinCode": "CLV",
        "addressList": [
            {
                "address": "5HejAfdWBh5voBx9FYBjtzXuK3YGfsEiteZqBQ6SghyBzrUK"
            },
            {
                "address": "5Fd1x5cNjKE3GkhGotHWPDEW7mrdcmB9AdjQ4PDUvWQwN5DP"
            },
            {
                "address": "5DC6vUJrjFrig5rdiUPWdnbruKNbovXbt3WdycK1zpe99LvF"
            },
            {
                "address": "5H4eMe6npkyNsb5xnysw4QESycDPLf6Dmvyrb2j9gpmbCNVP"
            },
            {
                "address": "5FcvLcqqnkxq2dPFHzXiLud9qinjxuzyDVDNHM3PDfBJLE14"
            },
            {
                "address": "5CoBiUFPGvwTxrV3rCduKApgoTg9XH1Esqnq5ed5nspWciKb"
            },
            {
                "address": "0x1b10b736cbc233bce60118178d02ecbba4c00000"
            },
            {
                "address": "5H4xdQQiBFKSGpm2mLQhoEQt9nPWdTUV9YN92NFpEVB5H5D9"
            },
            {
                "address": "5HQZCJcpnf8Uqd38hrXiureYKCZLNvAYXzxkE3Es6fmH5MfD"
            },
            {
                "address": "5EtiShd75EAreGyfQtUJb6YpgNDLeEmEo4oTGSPhMnYeWMeJ"
            }
        ],
        "pageNum": 1,
        "pageSize": 1000,
        "total": 10,
        "size": 1000
    },
    "id": 4763,
    "error": null
}
```

### 批量校验地址信息(queryAddressesInfo)

业务描述：获取地址信息检查地址，地址数据iv平台则返回，不属于则不返回；

#### **请求参数：**
|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|jsonrpc|String|32|Y|指定JSON-RPC协议版本的字符串，必须准确写为“2.0”|
|method|String|32|Y|要调用方法名称的字符串，|
|id|String|10|Y|已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。|
|params|JSONObject|    |N|调用方法所需要的结构化参数值，该成员参数可以被省略。|

**params参数详情:**

|**名称**|**类型**|**是否必需**|**描述**|
|:----|:----|:----|:----|
|coinCode |String|Y|币种简称|
|addressList|JSONArray|Y|地址集合|

**addressList参数详情:**

|**名称**|**类型**|**是否必需**|**描述**|
|:----|:----|:----|:----|
|address|String|Y|地址|
|memo|String|N |memo|


#### 请求参数样例:

```json
{
    "id":7415,
    "jsonrpc":"2.0",
    "method":"queryAddressesInfo",
    "params":{
        "addressList":[
            {
                "address":"0x1b10b736cbc233bce60118178d02ecbba4c00000",
                "memo":"123423423"
            },
            {
                "address":"n2GTZYadZnWtb3GausUiC8Gb5NsiKyywhy"
            },
            {
                "address":"TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
                "memo":""
            },
            {
                "address":"mo7PBDC68rRQ4K7vr5Gf5HDAWNKkojoitA",
                "memo":""
            }
        ],
        "coinCode":"CLV"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|coinCode |String|币种简称|
|addressList|JsonArray|地址集合|

**addressList参数详情:**

|**名称**|**类型**|**描述**|
|:----|:----|:----|
|address|String|地址|
|memo|String|memo|

#### 响应结果样例
```json
{
    "jsonrpc": "2.0",
    "method": "queryAddressesInfo",
    "result": [
        {
            "address": "0x1b10b736cbc233bce60118178d02ecbba4c00000",
            "memo": null
        },
        {
            "address": "TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
            "memo": null
        },
        {
            "address": "TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
            "memo": null
        },
        {
            "address": "TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
            "memo": null
        },
        {
            "address": "mo7PBDC68rRQ4K7vr5Gf5HDAWNKkojoitA",
            "memo": null
        }
    ],
    "id": 7415,
    "error": null
}
```

### 验证地址合法性(checkAddress)

描述：可用此接口验证某地址是否为一个合法地址，部分币需要验证Memo是否合法（如XRP,XLM）

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|jsonrpc|String|32|Y|指定JSON-RPC协议版本的字符串，必须准确写为“2.0”|
|method|String|32|Y|要调用方法名称的字符串，|
|id|String|10|Y|已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。|
|params|JSONObject|    |N|调用方法所需要的结构化参数值，该成员参数可以被省略。|

**params参数详情:**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode |String|32|Y|币种简称|
|address|String|128|Y|地址|
|memo|String|256|N|memo|

#### 请求参数样例:

```json
{
    "id":1376,
    "jsonrpc":"2.0",
    "method":"checkAddress",
    "params":{
        "address":"0x4734537B23F023ccacCe02972084dc0102183834",
        "coinCode":"ETH",
        "memo":"52405934"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|coinCode |String|币种简称（唯一）|
|address|String|仅返回合法性的地址|
|memo |String    |memo/tage|
|status|Integer    |1：验证通过；2：地址无效；3：memo/tag无效；4：必须填写memo/tag；5：当前地址未授权当前资产；6：当前地址未激活；|

#### 响应结果样例

```json
{
    "jsonrpc": "2.0",
    "method": "checkAddress",
    "result": {
        "coinCode": "ETH",
        "address": null,
        "memo": "52405934",
        "status": 5
    },
    "id": 1376,
    "error": null
}
```

### 获取充值地址(getDepositAddress)

业务描述：获取新的充值地址；

对于memo币种，每次返回新的memo

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|jsonrpc|String|32|Y|指定JSON-RPC协议版本的字符串，必须准确写为“2.0”|
|method|String|32|Y|要调用方法名称的字符串，|
|id|String|10|Y|已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。|
|params|JSONObject|    |N|调用方法所需要的结构化参数值，该成员参数可以被省略。|

**params参数详情:**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode |String|32|Y|币种简称|
|limit|long|13|N|获取地址数量；<br>默认是 1<br>最大100|

#### 请求参数样例:

```json
{
    "id":7909,
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "params":{
        "coinCode":"CLV",
        "limit":2
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|coinCode|String|币种简称（唯一）|
|addressList|JsonArray|地址集合|

 **addressList 对象**

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|address|String|地址|
|memo|String|memo 为空或者不存在是，忽略这个字段。|

#### 响应结果样例
```json
{
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "result":{
        "coinCode":"CLV",
        "addressList":[
            {
                "address":"1Lt7VuDty2d3VwN71My4RafvNDZWutJMSZ"
            },
            {
                "address":"1Ay8VXxbJ5gkbmmFVMqF1SqnfP6BPdqu1N"
            }
        ]
    },
    "id":2053,
    "error":null
}

```


示例：对于memo币种返回结果；

业务说明：1.XRP，XLM 主地址是所有用户共享的，

（对于单个用户 XRP，XLM  共享一个memo）；

2.通过API 获取地址与memo 返回新的memo，托管方需要绑定到账号上，使用方需要注意单个账号需要复用一个memo；

3.通过页面获取地址与memo 返回账号的memo；

```json
{
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "result":{
        "coinCode":"XRP",
        "addressList":[
            {
                "address":"rEtC4xAYJvtwDLJ9jZ4kHRHKbNoLLxSnfb",
                "memo": "1891539765"
            },
            {
                "address":"rEtC4xAYJvtwDLJ9jZ4kHRHKbNoLLxSnfb",
                "memo": "765438625"
            }
        ]
    },
    "id":2053,
    "error":null
}
{
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "result":{
        "coinCode":"EOS",
        "addressList":[
            {
                "address":"GC7YNBWTTLCMAODL2KRBGVN6PIHH25GVUYTSIOSC744TZOG53VFNQ247",
                "memo": "1891539765"
            },
            {
                "address":"GC7YNBWTTLCMAODL2KRBGVN6PIHH25GVUYTSIOSC744TZOG53VFNQ247",
                "memo": "765438625"
            }
        ]
    },
    "id":2053,
    "error":null
}
```

## 提币

### 发起提币申请(withdrawApply)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|requestOrderId|String|64|Y|交易唯一ID(外部订单号)|
|coinCode |String|32|Y|币种简称（唯一）|
|tokenAddress|String|64|N|合约地址，如果不是子资产填写，当前币种|
|address|String|128|Y|提币地址|
|memo|String|256|N|某些币种例如 XRP,EOS<br> 允许填写次级地址标签|
|amount|String|64|Y|具体数量|
|timestamp|Long|    |Y|订单时间戳|

```json
{
    "id":2732,
    "jsonrpc":"2.0",
    "method":"withdrawApply",
    "params":{
        "address":"5DC6vUJrjFrig5rdiUPWdnbruKNbovXbt3WdycK1zpe99LvF",
        "amount":"1",
        "coinCode":"CLV",
         "tokenAddress":"CLV",
        "request_order_id":"unique_12345",
        "memo":"918303154",
        "timestamp":"123456789123"
    }
}
```
#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|success|boolean|申请状态true成功；false失败；|
|message|String|消息，申请成功返回"";申请失败"失败原因"|
|requestOrderId|String|交易唯一ID(外部订单号)|
|coinCode |String|币种简称（唯一）|
|address|String|提币地址|
|memo|String|某些币种例如 XRP,EOS<br> 允许填写次级地址标签|
|amount|String|具体数量|
|timestamp|Long|订单时间戳|

```json
{
    "jsonrpc": "2.0",
    "method": "withdrawApply",
    "result": {
        "success": true,
        "message": null,
        "requestOrderId": "Q12345",
        "coinCode": "CLV",
        "address": "5DC6vUJrjFrig5rdiUPWdnbruKNbovXbt3WdycK1zpe99LvF",
        "memo": "918303154",
        "amount": "1",
        "timestamp": 1631527266688
    },
    "id": 8697,
    "error": null
}
```

### 根据请求订单号获取提币交易详情(queryByReqOrderId)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|requestOrderId |String|64|Y|外部主键|

```json
{
    "id":3088,
    "jsonrpc":"2.0",
    "method":"queryByReqOrderId",
    "params":{
        "reqOrderId":"unique_12345"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custodyOrderId|String|托管平台交易唯一ID|
|requestOrderId |String|交易唯一ID(外部)|
|orderType|enum|业务订单类型|
|orderStatus|enum|订单状态：默认，成功，失败|
|description|String|订单描述|
|orderTimeStamp|String|订单时间|
|coinCode|String|币种简称|
|assetCode|String|资产简称|
|fromAddress|String|转出地址|
|toAddress|String|转入地址（提币地址）|
|amount|String|提现数额|
|memo|String|交易memo(在某些币种里面也叫tag)|
|transactionFee|String|链上手续费|
|feeCoin|String|手续费币种|
|orderFee|String|业务手续费|
|transactionHash|String|交易哈希|
|transactionStatus|int|链上交易状态|
|transactionType|String|链上交易类型|
|blockHeight|Long|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|tokenAddress|String|合约地址|
|transactionIndex|String|交易索引|

```json
{
    "jsonrpc": "2.0",
    "result": {
        "custodyOrderId": "O1421117489923751936",
        "requestOrderId": "unique_12345",
        "orderType": "withdraw",
        "orderStatus": 1,
        "description": null,
        "orderTimeStamp": null,
        "coinCode": "ETH",
        "assetCode": "ETH",
        "fromAddress": "5HjKrwc7okP3uQaRYLBevfgQiupfcz7g99gzw2VkbDNEbDvy",
        "toAddress": "5H1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "amount": 8,
        "memo": "123456",
        "transactionFee": 0,
        "feeCoin": null,
        "orderFee": 0,
        "transactionHash": "0x869d061d9159b6ba6afd5e06da32cc571576a4b833162b544ff3d480c5fee07f",
        "transactionStatus": 1,
        "transactionType": null,
        "blockHeight": 1955496,
        "blockHash": "0x1b40913a952050d90879895422bac1309992c12d1520bacad4dabe9952567a6a",
        "chainCoin": "ETH",
        "tokenAddress": "test-1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "transactionIndex": 5
    },
    "id": 3088,
    "error": null
}
```

## 交易查询

### 通过时间查询获取已确认交易记录列表(transactions)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode|String|32|N|币种简称，不传则返回所有币种|
|orderType|enum（deposit / withdraw；）|32|Y<br>|订单交易类型|
|address|String |128|N |充值(提币)地址，不传则返回所有地址记录（地址过滤）|
|beginTime|Long|13|N|开始时间戳(毫秒), 如果传入, 交易确认时间小于等于这个的交易不会返回|
|endTime|Long|13|N|结束时间戳(毫秒), 如果传入, 交易确认时间大于等于这个的交易不会返回|

```json
{
    "id":2041,
    "jsonrpc":"2.0",
    "method":"transactions",
    "params":{
        "address":"",
        "coinCode":"CLV",
        "orderType":"withdraw"
    }
}
```

#### 响应结果:

#### 充值/提币

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custodyOrderId|String|托管平台交易唯一ID|
|coinCode |String|币种简称|
|coinName|String|币种名称|
|assetCode |String|资产简称|
|toAddress|String|充值目标地址（转入地址）|
|addressSourceType|String|来源地址类型（链上；内部）|
|memo|String|对于部分memo或tag币种, 返回memo或tag字符串|
|orderType|enum（deposit / withdraw）|业务交易类型：<br>deposit-充值订单<br>withdraw-提币订单|
|orderStatus|enum(-1,0,1,2)|充值业务交易状态：<br>0-In progress<br>1-Success<br>2-Failed<br><br>提币业务交易状态：<br>-2-To be confirmed<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed<br>|
|orderTimestamp|String|交易创建时间   （订单时间）日期格式日期格式|
|endTime|Long|交易结束时间戳（毫秒）|
|amount|String|充值金额数值 （链上精度）|
|orderAmount|String|订单金额(仅提币订单)|
|feeCoin|String|手续费币种(仅提币订单)|
|orderFee|String|手续费金额(仅提币订单)|
|transactionHash|String|交易哈希|
|blockHeight|String|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|tokenAddress|String|合约地址|
|timeStamp|Long|链上时间戳|
|transactionStatus|int|链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中|
|transactionIndex|String|交易索引|

```json
{
    "jsonrpc": "2.0",
    "method": "transactions",
    "result": [
        {
            "custodyOrderId": "O1421129840832020480",
            "coinCode": "CLV",
            "coinName": "CLV",
            "assetCode": null,
            "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": "1",
            "orderTimestamp": null,
            "endTime": 1608008208820,
            "amount": "86.1",
            "transactionHash": null,
            "blockHeight": "null",
            "blockHash": null,
            "chainCoin": null,
            "tokenAddress": null,
            "timeStamp": 1608008208820,
            "transactionStatus": "null",
            "transactionIndex": "null"
        },
        {
            "custodyOrderId": "O1421130706578309120",
            "coinCode": "CLV",
            "coinName": "CLV",
            "assetCode": null,
            "toAddress": "5FiTarH9mB8nKLFgyjRDDENZSyVXYEzf1iGkbGBKYQU3p9QY",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": "1",
            "orderTimestamp": null,
            "endTime": 1608008208820,
            "amount": "88",
            "transactionHash": null,
            "blockHeight": "null",
            "blockHash": null,
            "chainCoin": null,
            "tokenAddress": null,
            "timeStamp": 1608008208820,
            "transactionStatus": "null",
            "transactionIndex": "null"
        }
    ],
    "id": 2041,
    "error": null
}
```



---


### 根据订单号获取已确认交易详情(transactionById)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|orderType |String|16|Y|订单类型|
|custody_order_id|String |64|Y|iv订单号|

```json
{
    "id":9623,
    "jsonrpc":"2.0",
    "method":"transactionById",
    "params":{
        "custodyOrderId":"O1421117489923751936",
        "orderType":"deposit"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custodyOrderId|String|托管平台交易唯一ID|
|coinCode |String|币种简称|
|coinName|String|币种名称|
|assetCode |String|资产简称|
|toAddress|String|充值目标地址（转入地址）|
|addressSourceType|String|来源地址类型（链上；内部）|
|memo|String|对于部分memo或tag币种, 返回memo或tag字符串|
|orderType|enum（deposit / withdraw）|业务交易类型：<br>deposit-充值订单<br>withdraw-提币订单|
|orderStatus|enum(-1,0,1,2)|充值业务交易状态：<br>0-In progress<br>1-Success<br>2-Failed<br><br>提币业务交易状态：<br>-2-To be confirmed<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed<br>|
|orderTimestamp|String|交易创建时间   （订单时间）日期格式日期格式|
|endTime|Long|交易结束时间戳（毫秒）|
|amount|String|实际金额数值 （链上精度）|
|orderAmount|String|订单金额(仅提币订单)|
|feeCoin|String|手续费币种(仅提币订单)|
|orderFee|String|手续费金额(仅提币订单)|
|transactionHash|String|交易哈希|
|blockHeight|String|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|tokenAddress|String|合约地址|
|timeStamp|Long|链上时间戳|
|transactionStatus|int|链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中|
|transactionIndex|String|交易索引|


```json
{
    "jsonrpc": "2.0",
    "method": "transactionById",
    "result": {
        "custodyOrderId": "O1421117489923751936",
        "coinCode": "CLV",
        "coinName": "CLV",
        "assetCode": "CLV",
        "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
        "addressSourceType": null,
        "memo": null,
        "orderType": "deposit",
        "orderStatus": "1",
        "orderTimestamp": "null",
        "endTime": null,
        "amount": "88",
        "transactionHash": "0x1dc4b773621a372503135a60d28f090b6fecccdb8e7ed99604520df04c629b27",
        "blockHeight": null,
        "blockHash": "0xd8f814671a4592c572799bdc05a70273edeb950e077f63603a766936a454f100",
        "chainCoin": "CLV",
        "decimals": 18,
        "tokenAddress": null,
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null
    },
    "id": 9623,
    "error": null
}
```

---


### 通过时间查询获取确认中交易记录(pendingTransactions)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode|String|32|N|币种简称，不传则返回所有币种|
|orderType|enum（deposit / withdraw；）|32|Y<br>|订单交易类型|
|address|String |128|N |充值（提币）地址，不传则返回所有地址记录|
|beginTime|Long|13|N|开始时间戳(毫秒), 如果传入, 交易确认时间小于等于这个的交易不会返回|
|endTime|Long|13|N|结束时间戳(毫秒), 如果传入, 交易确认时间大于等于这个的交易不会返回|

```json
{
    "id":4880,
    "jsonrpc":"2.0",
    "method":"pendingTransactions",
    "params":{
        "address":"",
        "beginTime":1234567890123,
        "coinCode":"CLV",
        "orderType":"withdraw"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custody_order_id|String|托管平台交易唯一ID|
|coinCode |String|币种简称|
|coinName|String|币种名称|
|assetCode |String|资产简称|
|toAddress|String|充值目标地址（转入地址）|
|addressSourceType|String|来源地址类型（链上；内部）|
|memo|String|对于部分memo或tag币种, 返回memo或tag字符串|
|orderType|enum（deposit / withdraw）|业务交易类型：<br>deposit-充值订单<br>withdraw-提币订单|
|orderStatus|enum(-1,0,1,2)|充值业务交易状态：<br>0-In progress<br>1-Success<br>2-Failed<br><br>提币业务交易状态：<br>-2-To be confirmed<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed<br>|
|orderTimestamp|String|交易创建时间   （订单时间）日期格式|
|endTime|Long|交易结束时间戳（毫秒）|
|amount|String|实际金额数值 （链上精度）|
|    |    |    |
|    |    |    |
|    |    |    |
|transactionHash|String|交易哈希|
|blockHeight|String|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|tokenAddress|String|合约地址|
|timeStamp|Long|链上时间戳|
|transactionStatus|int|链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中|
|transactionIndex|String|交易索引|
|confirmingThreshold|Int|币种确认数阈值（有可能动态变化）|
|confirmedNum|Int|币种确认数|


---


```json
{
    "jsonrpc": "2.0",
    "method": "pendingTransactions",
    "result": [
        {
            "custodyOrderId": "O1421117489923751936",
            "coinCode": "CLV",
            "coinName": null,
            "assetCode": "CLV",
            "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": null,
            "orderTimestamp": null,
            "endTime": null,
            "amount": null,
            "transactionHash": "5",
            "blockHeight": null,
            "blockHash": "4",
            "chainCoin": "CLV",
            "tokenAddress": "TEST-5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "timeStamp": null,
            "transactionStatus": null,
            "transactionIndex": null,
            "confirmingThreshold": 0,
            "confirmedNum": 0
        },
        {
            "custodyOrderId": "O1421139045840322560",
            "coinCode": "CLV",
            "coinName": null,
            "assetCode": "CLV",
            "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": null,
            "orderTimestamp": null,
            "endTime": null,
            "amount": null,
            "transactionHash": "j",
            "blockHeight": null,
            "blockHash": "g",
            "chainCoin": null,
            "tokenAddress": null,
            "timeStamp": null,
            "transactionStatus": null,
            "transactionIndex": null,
            "confirmingThreshold": 0,
            "confirmedNum": 0
        },
        {
            "custodyOrderId": "O1425421598961172480",
            "coinCode": "CLV",
            "coinName": null,
            "assetCode": "CLV",
            "toAddress": "5G91wL8h5JDcGewZQ79VjT2hdUeCkN5Gy94xdVV2dMrW36R3",
            "addressSourceType": null,
            "memo": "ccc",
            "orderType": "withdraw",
            "orderStatus": null,
            "orderTimestamp": null,
            "endTime": null,
            "amount": null,
            "transactionHash": null,
            "blockHeight": null,
            "blockHash": null,
            "chainCoin": null,
            "tokenAddress": "CLV",
            "timeStamp": null,
            "transactionStatus": null,
            "transactionIndex": null,
            "confirmingThreshold": 0,
            "confirmedNum": 0
        }
    ],
    "id": 4880,
    "error": null
}
```
### 根据id获取确认中的交易详情(pendingTransactionById)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|orderType|Sring|32|Y|充值订单/提币订单的枚举|
|custody_order_id|String |64|Y|IV订单号|

```json
{
    "id":3264,
    "jsonrpc":"2.0",
    "method":"pendingTransactionById",
    "params":{
        "custodyOrderId":"O1421117489923751936",
        "orderType":"withdraw"
    }
}
```

#### 响应结果:

** 充值/提币:**

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custodyOrderId|String|托管平台交易唯一ID|
|coinCode |String|币种简称|
|coinName|String|币种名称|
|assetCode |String|资产简称|
|toAddress|String|充值目标地址（转入地址）|
|    |String|来源地址类型（链上；内部）|
|memo|String|对于部分memo或tag币种, 返回memo或tag字符串|
|orderType|enum|业务交易类型：<br>deposit-充值订单<br>withdraw-提币订单|
|orderStatus|enum|充值业务交易状态：<br>0-In progress<br>1-Success<br>2-Failed<br><br>提币业务交易状态：<br>-2-To be confirmed<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed<br>|
|orderTimestamp|String|交易创建时间   （订单时间）日期格式|
|amount|String|充值金额数值 （链上精度）|
|orderAmount|String|订单金额(仅提币订单)|
|feeCoin|String|手续费币种(仅提币订单)|
|orderFee|String|手续费金额(仅提币订单)|
|transactionHash|String|交易哈希|
|blockHeight|String|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|tokenAddress|String|合约地址|
|timeStamp|Long|链上时间戳|
|transactionStatus|int|链上交易状态|
|transactionIndex|String|交易索引|
|confirmations|Long|区块确认数（阈值）|
|confirmedNum|Long|已确认区块数： 已经确认多少区块，最新高度减去交易高度|
|endTime|String|结束时间|
|decimals|int|链精度|

```json
{
    "jsonrpc": "2.0",
    "method": "pendingTransactionById",
    "result": {
        "custodyOrderId": "O1421117489923751936",
        "coinCode": "CLV",
        "coinName": "CLV",
        "assetCode": "CLV",
        "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
        "addressSourceType": null,
        "memo": null,
        "orderType": "withdraw",
        "orderStatus": "-1",
        "orderTimestamp": "1608008208833",
        "endTime": 1608008208833,
        "amount": "2",
        "transactionHash": "5",
        "blockHeight": null,
        "blockHash": "4",
        "chainCoin": "CLV",
        "tokenAddress": "TEST-5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null,
        "confirmedNum":0,
        "confirmations": 0,
        "decimals": 18
    },
    "id": 3264,
    "error": null
}
```

### 通过txHash 查询交易(transactionByTxHash)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode|String|32|Y|币种简称，不传则返回所有币种|
|txHash|String|13|Y|链上交易hash|

```json
{
    "jsonrpc":"2.0",
    "method":"transactionByTxHash",
    "id":1,
    "params":{
        "coinCode":"ETH",
        "txHash":"0x869d061d9159b6ba6afd5e06da32cc571576a4b833162b544ff3d480c5fee07f"
    }
}
```
#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custody_order_id|String|托管平台交易唯一ID|
|coinCode |String|币种简称|
|coinName|String|币种名称|
|assetCode |String|资产简称|
|toAddress|String|充值目标地址（转入地址）|
|addressSourceType|String|来源地址类型（链上；内部）|
|memo|String|对于部分memo或tag币种, 返回memo或tag字符串|
|orderType|enum（deposit / withdraw）|业务交易类型：<br>deposit-充值订单<br>withdraw-提币订单|
|orderStatus|enum(-1,0,1,2)|充值业务交易状态：<br>0-In progress<br>1-Success<br>2-Failed<br><br>提币业务交易状态：<br>-2-To be confirmed<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed<br>|
|orderTimestamp|String|交易创建时间   （订单时间）日期格式时间格式|
|endTime|Long|交易结束时间戳（毫秒）|
|amount|String|实际金额数值 （链上精度）|
|orderAmount|String|订单金额(仅提币订单)|
|feeCoin|String|手续费币种(仅提币订单)|
|orderFee|String|手续费金额(仅提币订单)|
|transactionHash|String|交易哈希|
|blockHeight|String|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|decimals|int|比重精度|
|tokenAddress|String|合约地址|
|timeStamp|Long|链上时间戳|
|transactionStatus|int|链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中|
|transactionIndex|String|交易索引|

```json
{
    "jsonrpc": "2.0",
    "method": "transactionByTxHash",
    "result": {
        "custodyOrderId": "O1421138423309139968",
        "coinCode": "ETH",
        "coinName": "ETH",
        "assetCode": "ETH",
        "toAddress": "5H1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "addressSourceType": null,
        "memo": "123456",
        "orderType": "withdraw",
        "orderStatus": "1",
        "orderTimestamp": "1608008208820",
        "endTime": 1608008208820,
        "amount": "8",
        "transactionHash": "0x869d061d9159b6ba6afd5e06da32cc571576a4b833162b544ff3d480c5fee07f",
        "blockHeight": null,
        "blockHash": "0x1b40913a952050d90879895422bac1309992c12d1520bacad4dabe9952567a6a",
        "chainCoin": "ETH",
        "decimals": 18,
        "tokenAddress": "test-1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null
    },
    "id": 6697,
    "error": null
}
```


### 获取交易区块高度(blockHeight)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|chainCoin|String|32|N|主网币,默认不填为获取所有数据|

```json
{
    "jsonrpc":"2.0",
    "method":"blockHeight",
    "id":86,
    "params":{
    }
}
```
#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|coinCode |String|币种简称|
|blockHeight|String|区块高度|
|chainCoin|String|主网币|

```
{
    "jsonrpc": "2.0",
    "method": "blockHeight",
    "result": [
        {
            "coinCode": "ETH",
            "blockHeight": "11258460",
            "chainCoin": "ETH"
        },
        {
            "coinCode": "USDT_ERC20",
            "blockHeight": "11258460",
            "chainCoin": "ETH"
        },
        {
            "coinCode": "BNB_BSC",
            "blockHeight": "13358248",
            "chainCoin": "BSC"
        },
        {
            "coinCode": "BTC",
            "blockHeight": "0",
            "chainCoin": "BTC"
        },
        {
            "coinCode": "USDT_TRC20",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "TRX",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "CLV",
            "blockHeight": "0",
            "chainCoin": "CLV"
        },
        {
            "coinCode": "BSC",
            "blockHeight": "13358248",
            "chainCoin": "BSC"
        },
        {
            "coinCode": "BTT",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "JUST",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "DOT",
            "blockHeight": "7568448",
            "chainCoin": "DOT"
        },
        {
            "coinCode": "WND",
            "blockHeight": "7865213",
            "chainCoin": "WND"
        },
        {
            "coinCode": "ATOM",
            "blockHeight": "7806558",
            "chainCoin": "ATOM"
        }
    ],
    "id": 86,
    "error": null
}
```

### 通过BlockHeight查询交易(transactionByBlockHeight)

#### **请求参数：**

|**名称**|**类型**|**长度**|**是否必需**|**描述**|
|:----|:----|:----|:----|:----|
|coinCode|String|32|Y|币种简称，不传则返回所有币种|
|blockHeight|Long|13|Y|链上区块高度|

```json
{
    "jsonrpc":"2.0",
    "method":"transactionByBlockHeight",
    "id":1,
    "params":{
        "coinCode":"ETH",
        "blockHeight":13189073
    }
}
```
#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|custody_order_id|String|托管平台交易唯一ID|
|coinCode |String|币种简称|
|coinName|String|币种名称|
|assetCode |String|资产简称|
|toAddress|String|充值目标地址（转入地址）|
|addressSourceType|String|来源地址类型（链上；内部）|
|memo|String|对于部分memo或tag币种, 返回memo或tag字符串|
|orderType|enum（deposit / withdraw）|业务交易类型：<br>deposit-充值订单<br>withdraw-提币订单|
|orderStatus|enum(-1,0,1,2)|充值业务交易状态：<br>0-In progress<br>1-Success<br>2-Failed<br><br>提币业务交易状态：<br>-2-To be confirmed<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed<br>|
|orderTimestamp|String|交易创建时间   （订单时间）日期格式|
|endTime|Long|交易结束时间戳（毫秒）|
|amount|String|实际金额数值 （链上精度）|
|orderAmount|String|订单金额(仅提币订单)|
|feeCoin|String|手续费币种(仅提币订单)|
|orderFee|String|手续费金额(仅提币订单)|
|transactionHash|String|交易哈希|
|blockHeight|String|区块高度|
|blockHash|String|区块哈希|
|chainCoin|String|链币种|
|decimals|int|比重精度|
|tokenAddress|String|合约地址|
|timeStamp|Long|链上时间戳|
|transactionStatus|int|链上交易状态:1-链上成功，-1-链上失败，2-链上回滚，10-区块确认中|
|transactionIndex|String|交易索引|


```json
{
    "jsonrpc": "2.0",
    "method": "transactionByBlockHeight",
    "result": {
        "custodyOrderId": "O1425074584968757248",
        "coinCode": "ETH",
        "coinName": "ETH",
        "assetCode": "ETH",
        "toAddress": "0x4734537B23F023ccacCe02972084dc0102183834",
        "addressSourceType": "transfer_out",
        "memo": "memo-test",
        "orderType": "deposit",
        "orderStatus": "1",
        "orderTimestamp": "1234567890123",
        "endTime": 1234567890123,
        "amount": "1",
        "transactionHash": "0x636d54821f9ef6e4332d6d23a6a4f8105aa03c952f645524d5321daafea49556",
        "blockHeight": null,
        "blockHash": "0x174af6b12a8d9e041914102751c27e3dd6d7d43b9dd7ebb55adbc481354d7b11",
        "chainCoin": "ETH",
        "decimals": 18,
        "tokenAddress": "address-test",
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null
    },
    "id": 2320,
    "error": null
}
```

