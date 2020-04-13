# 概述

本文档目的是为了商户接口定义规范，以便商户能快速接入支付平台接口。

### 开发准备

| 准备资料 | 获取方式 |
| ------- | ------- |
| 商户号 | 商户账号开通后，会发送到指定邮箱 |
| 商户密钥 | 商户账号开通后，会发送到指定邮箱 |

测试地址：www.nasotc.com

商户号：100001

商户密钥：ia0mwxR6vK7FpFQPBCAbko7eMHPl7Jkq


# 充值

用户发起充值请求时，平台根据要求创建请求参数提交到充值平台，充值平台会提供一个付款码给充值用户进行扫描支付，成功收到付款后，平台会发起回调通知平台用户充值情况。


### Part 01：请求参数

请求方式：POST

同步请求：https://www.cncbes.com/paylink/web

异步请求：https://www.cncbes.com/paylink/async

| 参数名称 | 参数类型 | 是否必填 | 参与签名 | 参数说明 | 参数示例 |
| ------- | ------- | ------- | ------- | ------- | ------- |
| merchantId | integer | 是 | 是 | 商户号 | 100001 |
| merUserId | string | 是 | 是 | 用户唯一标识 | u01 |
| merOrderId | string | 是 | 是 | 商户订单号 | 2020 |
| orderAmount | string | 是 | 是 | 订单总额（保留两位小数）| 100.00 |
| pickupUrl | string | 是 | 是 | 页面跳转通知地址 | |
| receiveUrl | string | 是 | 是 | 服务端回调通知地址 | |
| payChannelId | integer | 是 | 是 | 支付通道ID | 102 |
| signType | string | 否 | 否 | 签名方式，固定值：MD5 | MD5 |
| signature | string| 是 | 否 | 请求签名签名 | |

### Part 02：签名机制

设所有需要参与签名的参数集合为集合M，将集合M的参数按照参数名ASCII码从小到大排序（字典序），并拼接成字符串stringA。字符串stringA和商户密钥拼接成字符串stringB，然后对字符串stringB进行MD5运算，再将得到的字符串所有字符转换为大写，得到签名字符串。


### Part 03：签名Demo

```
<?php
    // 参与签名参数
    $data = [
        'merchantId'   => 100001,
        'merUserId'    => '9878458',
        'merOrderId'   => '2019092315361219709',
        'orderAmount'  => 1000.00,
        'pickupUrl'    => '页面跳转通知地址',
        'receiveUrl'   => '服务端回调通知地址',
        'payChannelId' => 1
    ];   
    // 参数排序
    ksort($data);
    $signStr = "";
    foreach ($data as $key => $val) {
        $signStr = $signStr . $val;
    }
    // 商户密钥
    $merKey = 'ia0mwxR6vK7FpFQPBCAbko7eMHPl7Jkq';
    // MD5签名
    $signature = strtoupper(md5($signStr.$merKey));
    return $signature;
?>
```

### Part 04：请求返回结果

在对商户的请求数据处理完成后，会将处理的结果数据通过系统程序通知给商户网站。这些处理结果数据包括页面跳转同步通知和服务器异步通知。

| 参数名称 | 参数类型 | 是否必填 | 参与签名 | 参数说明 | 参数示例 |
| ------- | ------- | ------- | ------- | ------- | ------- |
| errCode | string | 是 | 否 | 错误码，0成功，其它为失败 | 0 |
| errMsg | string | 是 | 否 | 错误提示消息 | SUCCESS |
| result | object | 是 | 否 | 业务参数 | |

**result业务参数**

| 参数名称 | 参数类型 | 是否必填 | 参与签名 | 参数说明 | 参数示例 |
| ------- | ------- | ------- | ------- | ------- | ------- |
| orderStatus | integer | 是 | 是 | 充值状态，0=未支付，1=成功支付，2=用户取消，3=订单超时，4=待审核，5=充值失败 | 0 |
| merOrderId | string | 是 | 是 | 商户订单号 | |
| orderAmount | number | 是 | 是 | 订单金额 | 100.00 |
| nonceStr | string | 是 | 是 | 随机字符串 |  |
| timeStamp | string | 是 | 是 | 通知返回时间戳 | |
| signature | string | 是 | 否 | 签名 | |