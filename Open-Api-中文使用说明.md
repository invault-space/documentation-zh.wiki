1. Welcome to the invault-api wiki!

# 对接流程说明
1. **生成密钥**，详情可见密钥生成说明
2. **申请Api-key且绑定生成密钥中的公钥**
3. 依照请求说明及接口详情说明访问接口，根据开发语言选择SDK，其中已封装调用方法
4. 对接访问接口顺序，详情可见交易时序图

# 密钥生成说明
为了保证账户及资产安全，请求接口参数需要使用签名手段保证安全，
其中签名需要生成公私密钥对。

1. 下载工具SDK，[下载地址](https://github.com/invault-space)
2. 加载至项目中使用工具类中RSAUtils.genKeyPair方法生成公私钥
sdk中密钥生成示例:**详情可以看sdk中GenerateDemo类**

```
public class GenerateDemo {
    public static void main(String[] args) {
        // 1.生成公私密钥对,仅生成一次即可
        Map<String,String> keyMap = RSAUtils.genKeyPair();
        // 获取私钥，用于加密信息
        String privateKey = keyMap.get("privateKey");
        System.out.println("随机生成的私钥为:" + privateKey);
        // 获取公钥，用于平台绑定
        String publicKey = keyMap.get("publicKey");
        System.out.println("随机生成的公钥为:" + publicKey);
    }
}
```

# 签名算法-RSA
Invault平台使用RSA技术利用生成的公私钥进行签名验证，保证数据传输过程的安全性。
1. privateKey - 私钥加签
2. publicKey - 公钥验签

sdk中加签示例:**详情可以看sdk中SignDemo类**
```
    public static void main(String[] args) {
        // 字符串
        String data = "需要加签的数据";

        // 生成签名-- privateKey 为生成的私钥
        String sign = SignUtils.sign(privateKey,data);
        System.out.println("生成签名:"+sign);

        // 验证签名-- 
        Boolean result = SignUtils.verifySign(data,sign,publicKey);
        System.out.println("验签结果:"+result);
    }
```


# JSON-RPC 2.0 规范
为了保持对接过程中的数据规范，采用JSON-RPC 2.0规范，

工具SDK中已提供封装方法和使用说明类

规范详情可见，[文档说明手册](https://www.jsonrpc.org/specification)

# 使用示例

具体可以查看Example调用示例，我们以java为例子

https://github.com/invault-space/invault-api-java/tree/main/src/main/java/encry/example

# 自定义开发说明
描述：平台不强制使用SDK对接，您可以按照下方的规则，自定义发起网络请求完成对接

## 协议规则
|||
|--|--|
|传输方式|为保证交易安全性，采用HTTPS传输  |
|提交方式|采用POST方法提交  |
|数据格式|提交和返回数据都为JSON格式  |
|字符编码|UTF-8字符编码  |
|签名算法|RSA，详情见签名算法  |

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
    "method": "queryAssets",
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
    "method": "queryAssets",
    "result": null,
    "id": 2053,
    "error": {
        "code": "02012",
        "message": "币种参数不允许为空"
    }
}
```


# 交易时序图
## 充值流程
[![image.png](https://i.postimg.cc/k5zgVpwk/image.png)](https://postimg.cc/VS98p4xR)

## 提币流程
[![image.png](https://i.postimg.cc/v8WZBXnN/image.png)](https://postimg.cc/G9mCgFqF)