
Object Architecture Graph
团队-后台开发 > Data For GE > image2020-11-9_19-4-59.png

Description
     YI Cloud includes three kinds of servers or services, of which are Web Server providing service to app API interfaces and device interfaces, P2P Server act as the midium between App and YI device when use the live stream function, Relay Server is used for the backup if direct connection between App and YI device, and both of them will interact with each other through Relay Server.

Firstly, YI App and YI SDK interact with YI Cloud service through HTTPS protocol. 
Second, if YI device interact with YI Cloud service to get or update some parameters, then through HTTPS protocol.
Thirdly, if YI App or SDK want to use live stream, then App or SDK and YI device will interact with YI Cloud service through UDP protocol first,
if succeed, then established P2P connection between App and YI device, but if failed then try to use Relay Cloud service to establish connection through TCP protocol.
Third-Party Cloud joined, will interact with YI Cloud through HTTPS protocol.
Interaction Graph


团队-后台开发 > Data For GE > image2020-11-9_16-38-8.png

Interaction Process
YI Service will generate AppId, AppSecret and configure the related authorities according to AppId；
YI Service will send AppId, AppSecret to third-party customers；
Three-Party Service will call YI Service with AppId above to get YI Service Token through Https protocol；
Android and iOS will use the token got above to interact with YI Service through Https protocol；

YI device(IPC) interact with YI Cloud Service through Https protocol among the common functions;
If App want to watch live steam, need to establish P2P connection with YI device, both of App and YI device firstly connect to the P2P Server through UDP protocol, 
if succeed, then they connected each other. But if failed, they will try to use TCP protocol to interact with Relay Cloud Service.
System Architecture Graph
团队-后台开发 > Data For GE > image2020-11-9_19-42-12.png

Simple Description
      The whole system use microservice architecture according to different business domain. At the same time, adopted service cluster to keep the high availability and stability. And use the related technology to handle different issues, such as limit stream, service fallback, the trace of service calling chain and so on.

Current API Doc


DOMAIN=fat1-api-us.xiaoyi.com



DOMAIN=openapi-us.xiaoyi.com





Obtain your APPID and SecretKey.

Example:

AppID	SecretKey
31d7cd689aa946bda571ec27c0653a0c
XXYIM75p8x0iWVFSIgqEKwFprpRSVaxY
Signing Process
Generating KeyTime
Get the Unix timestamp(second) "StartTimestamp" corresponding to the current time.
Calculate the Unix timestamp "EndTimestamp" corresponding to the signature expiry time based on the timestamp above and the expected validity period of the signature.
Splice the signature validity period in the format of StartTimestamp;EndTimestamp.
Example:

keyTime=1581782400;1581786000

Generating SignKey
Calculate the message digest (hash value) using HMAC-SHA1 with SecretKey as the key and KeyTime as the message, which is SignKey.

Pseudocode:

SignKey=HMAC-SHA1(SecretKey, KeyTime)

Generating HttpParametersString
Traverse the HTTP request parameters, generate the key-to-value mapping "Map" and the key list "KeyList", where key is converted to lowercase and value is UrlEncoded.
Sort the KeyList in lexicographical order.
UrlEncode the keys in the Map and KeyList and convert them to lowercase too.
Splice all key-value pairs in the Map in the order of the KeyList in the format of key1=value1&key2=value2&key3=value3, which is the HttpParametersString.
Generating Signature
Calculate the message digest using HMAC-SHA1 with SignKey as the key and [HttpParametersString ] as the message, which is the Signature.

 HttpParametersString：Need to exclude keytime and sign.


Signature Use
Pass as an HTTP request parameter (be sure to UrlEncode), such as https://api.us.xiaoyi.com/user_token?appId=12345678&keyTime=1581782400;1581786000&sign=xxxxxx&client_token=xxxxx

Service API for Alder
Get Token Process
团队-后台开发 > Data For GE > Alder-YI  Security Token.png

Generate OpenId (Yi User ID)
URL	https://{DOMAIN}/bm/v1/gen_openid
Request Method	POST
Content-Type	application/json
Parameters	




Name	Type	Required	Description
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Request Example	


curl -H "Content-Type:application/json" -X POST -d '{"appid":"31d7cd689aa946bda571ec27c0653a0c","keyTime":"1581782400;1581786000","sign":"h1D2EqiyxOatM+1sqVqEv03Nq3U="}' https://{DOMAIN}/bm/v1/gen_openid


Response	




Name	Type	Required	Description
code	Integer	Yes	
msg	String	Yes	
openId
String	Yes	
32bit YI UserID




Response Example	


{
"code":20000,
"msg":"success",
"data":{
	"openId":"32bit YI UserID"	
}
}


Description	
 

Get User Token
URL	https://{DOMAIN}/bm/v1/user_token
Request Method	GET
Content-Type	
Parameters	






Name	Type	Required	Description
openId	String	Yes	YI User ID
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Request Example	


curl https://{DOMAIN}/bm/v1/user_token?openId=cb6c3cf33131495c9f4729bdb5e849c0&appid=31d7cd689aa946bda571ec27c0653a0c&keyTime=1581782400;1581786000&sign=h1D2EqiyxOatM+1sqVqEv03Nq3U%3D


Response	




Name	Type	Required	Description
code	String	Yes	
token

String	Yes	
expiresTime	long	Yes	




Response Example	


{
"code":20000,
"data":{
	"accessToken:"31d7cd68-9aa9-46bd-a571-ec27c0653a0c",
	"expiresTime":182222
}
}


Description	

Arm/Disarm (unrealized)
URL	https://{DOMAIN}/bm/v1/arm
Request Method	POST
Content-Type	 application/json
Parameters	




Name	Type	Required	Description
...	


openId	String	Yes	YI User ID
did	String	Yes	Camera Id
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Description	
To be discuss

 

Subscribe cloud storage (not used)
URL	https://{DOMAIN}/bm/v1/cloud/subscribe
Request Method	POST
Content-Type	 application/json
Parameters	




Name	Type	Required	Description
did	String	Yes	Camera Id
openId	String	Yes	
YI User ID

startTime	long	Yes	Unix timestamp(second)
endTime	long	Yes	Unix timestamp(second)
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Request Example	


curl -H "Content-Type:application/json" -X POST -d '{"did":"FFCNY0593SAVGQ171207","openId":"cb6c3cf33131495c9f4729bdb5e849c0","startTime":"1582539121","endTime":"1582539121","appid":"31d7cd689aa946bda571ec27c0653a0c","keyTime":"1581782400;1581786000","sign":"h1D2EqiyxOatM+1sqVqEv03Nq3U="}' https://{DOMAIN}/bm/v1/cloud/subscribe


Response	




Name	Type	Required	Description
code	Integer	Yes	
msg	String	Yes	




Response Example	


{
"code":20000,
"msg":"success"
}


Description	
 

Cancel cloud storage (not used)
URL	https://{DOMAIN}/bm/v1/cloud/cancel
Request Method	POST
Content-Type	 application/json
Parameters	




Name	Type	Required	Description
did	String	Yes	Camera Id
openId	String	Yes	YI User ID
endTime	long	Yes	Unix timestamp(second)
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Request Example	


curl -H "Content-Type:application/json" -X POST -d '{"openId":"cb6c3cf33131495c9f4729bdb5e849c0","endTime":"1582539121""appid":"31d7cd689aa946bda571ec27c0653a0c","keyTime":"1581782400;1581786000","sign":"h1D2EqiyxOatM+1sqVqEv03Nq3U="}' https://{DOMAIN}/bm/v1/cloud/cancel


Response	




Name	Type	Required	Description
code	Integer	Yes	
msg	String	Yes	




Response Example	


{
"code":20000,
"msg":"success"
}


Description	


Get Camera List
URL	https://{DOMAIN}/bm/v1/cameralist
Request Method	GET
Content-Type	
Parameters	




Name	Type	Required	Description
openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Request Example	


curl https://{DOMAIN}/bm/v1/cameralist/cb6c3cf33131495c9f4729bdb5e849c0?appid=31d7cd689aa946bda571ec27c0653a0c&keyTime=1581782400;1581786000&sign=h1D2EqiyxOatM+1sqVqEv03Nq3U%3D 


Response	




Name	Type	Required	Description
code	Integer	Yes	
did	String	Yes	
uid	String	Yes	
name	String	No	
state	Integer	Yes	0-off;1-on




Response Example	


{
"code":20000,
"msg":"success",
"data":[
	{"did":"11APU8E6GNWV5ED8111A","uid":"TNPUSAJ-474458-HSWYV",
	"name":"Home1","state":1},
	{"did":"117NJGY2WHGNFZ87111A","uid":"TNPUSAJ-474458-HSWYV",
	"name":"Home2","state":0}
	]
}




Description	
Remove user
URL	https://{DOMAIN}/bm/v1/user/{openId}
Request Method	DELETE
Content-Type	application/json
Parameters	




Name	Type	Required	Description
openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Request Example	


curl -H "Content-Type:application/json" -X DELETE -d '{"appid":"31d7cd689aa946bda571ec27c0653a0c","keyTime":"1581782400;1581786000","sign":"h1D2EqiyxOatM+1sqVqEv03Nq3U="}' https://{DOMAIN}/bm/v1/user/cb6c3cf33131495c9f4729bdb5e849c0


Response	




Name	Type	Required	Description
code	Integer	Yes	
msg	String	Yes	




Response Example	


{
"code":20000,
"msg":"success"
}


Description	


Notification for Service
Alert / Bind
URL	third-party provide
Request Method	POST
Content-Type	 application/json
Parameters	




Name	Type	Required	Description
title	String	Yes	
type	int	Yes	
3-bind;

401-motion detect;

402-people detect;

403-baby crying detect;

404-motion tracking;

405-abnormal audio detect;

601-camera edit;

602-camera del;

message	String	Yes	
did	String	Yes	
timestamp	Long	Yes	
openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	




Response	




Name	Type	Required	Description
code	Integer	Yes	
msg	String	Yes	




Description	


{
"code":20000,
"msg":"success"
}


Cloud Service (new added on 20201019)
Delete Camera 
URL	https://{DOMAIN}/bm/v1/camera/remove
Request Method	DELETE
Content-Type	
Parameters	


Name

Type

Required

Description

openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	
uid	String	Yes	


Request Example	


curl https://{DOMAIN}/bm/v1/camera/remove?appId=3Idw0k0OG5QGiGVlsnn8bAEFCwVxkrCm&openId=ylQb9Kz1WWaNnYhAHDaTBgdA0dhyUrn1&sign=bJPtT%2BCnrhz7hmlMOp7x6cloF8Y=&uid=TNPUSAE-561770-FTBYR&keyTime=1598244331;1698244931



Response	


Name

Type

Required

Description

code	Integer	Yes	
msg	String	Yes	


Response Example	


{
    "code": 20000,
    "msg": "success",
    "data": null
}





Description	
Upgrade Order
URL	https://{DOMAIN}/bm/v1/order/upgrade
Request Method	POST
Content-Type	
Parameters	


Name

Type

Required

Description

openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	
uid
String	Yes	
appSystem
Integer	no	
1-IOS 
2-Android 
3-PC
DEFAULT:2


Request Example	


curl -X POST "https://{DOMAIN}/bm/v1/order/upgrade" -H "accept: /" -H "Content-Type: application/json" -d '{ "appId": "3Idw0k0OG5QGiGVlsnn8bAEFCwVxkrCm", "appSystem": 0, "keyTime": "1602847281;1602847881", "openId": "ylQb9Kz1WWaNnYhAHDaTBgdA0dhyUrn1", "sign": "h1D2EqiyxOatM+1sqVqEv03Nq3U=", "uid": "TNPUSAK-398790-PDZTJ"}'


Response	


Name

Type

Required

Description

code	Integer	Yes	
msg	String	Yes	
data	String	No	orderCode


Response Example	


{
  "msg": "success",
  "code": 20000,
  "data": "2010161115561520446377"
}





Description	
Cancel Order 
URL	https://{DOMAIN}/v1/order/cancel
Request Method	POST
Content-Type	
Parameters	


Name

Type

Required

Description

openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	
orderCode
String	Yes	
appSystem
Integer	no	
1-IOS 
2-Android 
3-PC
DEFAULT:2


Request Example	
curl -X POST "https://{DOMAIN}/bm/v1/order/cancel" -H "accept: */*" -H "Content-Type: application/json" -d ‘{ "appId": "3Idw0k0OG5QGiGVlsnn8bAEFCwVxkrCm", "appSystem": 0, "keyTime": "1602847281;1602847881", "openId": "ylQb9Kz1WWaNnYhAHDaTBgdA0dhyUrn1", "orderCode": "2010161115561520446377", "sign": "h1D2EqiyxOatM+1sqVqEv03Nq3U="}'

Response	


Name

Type

Required

Description

code	Integer	Yes	
msg	String	Yes	


Response Example	


{
    "code": 20000,
    "msg": "success",
    "data": null
}





Description	


Renew Order 
URL	https://{DOMAIN}/v1/order/renew
Request Method	POST
Content-Type	
Parameters	


Name

Type

Required

Description

openId	String	Yes	
appId	String	Yes	
keyTime	String	Yes	
sign	String	Yes	
orderCode
String	Yes	
appSystem
Integer	no	
1-IOS 
2-Android 
3-PC
DEFAULT:2


Request Example	
curl -X POST "https://{DOMAIN}/bm/v1/order/renew" -H "accept: /" -H "Content-Type: application/json" -d '{ "appId": "3Idw0k0OG5QGiGVlsnn8bAEFCwVxkrCm", "appSystem": 0, "keyTime": "1602847281;1602847881", "openId": "ylQb9Kz1WWaNnYhAHDaTBgdA0dhyUrn1", "orderCode": "2010161115561520446377", "sign": "h1D2EqiyxOatM+1sqVqEv03Nq3U="}'

Response	


Name

Type

Required

Description

code	Integer	Yes	
msg	String	Yes	
data	String	No	orderCode


Response Example	


{
  "msg": "success",
  "code": 20000,
  "data": "2010161115561520446377"
}





Description	
