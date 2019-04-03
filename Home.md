Java/JavaScript生成和解析二维码

Java生成和解析二维码:
生成和解析二维码需要用到第三方的包： QRCODE.jar。
二维码如何实现不用关心，只需要了解下面两个方法:
生成二维码qrCodeEncode：把字符串写进二维码，并且生成图片到filePath。
解析二维码qrCodeDecode：把二维码信息从imageFile中读取出来。

JavaScript生成和解析二维码:
首先需要第三方的js文件：jquery.qrcode.min.js，为了让它可以工作，还需要jquery的js。
$('#qrcode').qrcode({render:'canvas',text:"微信搜索公众号：浩Coding",width:260,height:260});
