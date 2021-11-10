1. Welcome to the invault-api wiki!

# 对接流程说明
1. **生成密钥**，详情可见密钥生成说明
2. **请求数据加签**，详情可见签名算法-RSA
3. 其中数据需要符合JSON-RPC 2.0规范
4. **申请Api-key且绑定生成密钥中的公钥**
5. 依照请求说明及接口详情说明访问接口
6. 对接访问接口顺序，详情可见交易时序图

# 密钥生成说明
为了保证账户及资产安全，请求接口参数需要使用签名手段保证安全，
其中签名需要生成公私密钥对。

1. 下载工具SDK-java-sdk-v1，[下载地址](https://github.com/jiajiaone/invault-api/blob/main/java-sdk-v1.jar)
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

工具SDK中已提供封装方法和使用说明类：**RPCResult**

规范详情可见，[文档说明手册](https://www.jsonrpc.org/specification)

# 对接需要参数示例

**详情可以看sdk中ApplyDemo类**

```
public class ApplyDemo {
    /**
     * 假设生成私钥如下
     */
    private static String privateKey = "MIIEvQIBADANBgkqhkiG9w0BAQEFA...........";
    /**
     * 完成api设置，保存公钥后平台返回key如下
     */
    private static String keyStr = "83c846b2433348da837b3aeb2e76fea6";
    public static void main(String[] args) {
        // DemoMessage为参数实体
        DemoMessage message = new DemoMessage();
        message.setName("小明");
        message.setAge(18);
        message.setAddress("上海市");
        
        // 符合JSON-RPC 2.0 ， queryAssetList为每个接口的method
        RPCResult rpcResult = RPCResult.placeDate("queryAssets",message);
        
        // 转化为json字符串
        String data = JSON.toJSONString(rpcResult);
        
        System.out.println("header头部信息~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        Long timeStamp = SignUtils.getCurrentTimestamp();
        System.out.println("当前时间戳:"+ timeStamp);
        System.out.println("平台返回key:"+ keyStr);
        
        // 生成签名--
        String sign = SignUtils.sign(privateKey,data);
        System.out.println("生成签名:"+sign);
        System.out.println("body信息~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        System.out.println("正常参数:"+data);
    }
}
```

# 交易时序图
## 充值流程
[![image.png](https://i.postimg.cc/k5zgVpwk/image.png)](https://postimg.cc/VS98p4xR)

## 提币流程
[![image.png](https://i.postimg.cc/v8WZBXnN/image.png)](https://postimg.cc/G9mCgFqF)


