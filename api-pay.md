#### 格式
> HTTP1.0 POST /pay

#### 参数

* `stripeToken` 客户端结合SDK根据`card number`生成的token，必填；
* `amount` 支付总金额,测试必填；

#### 示例

`{"stripeToken":"tok_185wIKHOo7b2uUH8XDGc1roE","amount":230}`