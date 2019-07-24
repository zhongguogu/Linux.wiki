```
HTTP ERROR 403
Problem accessing /job/pdf-marker-api/configSubmit. Reason:

No valid crumb was included in the request
Powered by Jetty:// 9.4.z-SNAPSHOT
```
如上是报错内容，解决方法如下，参考https://stackoverflow.com/questions/44711696/spinnaker-403-no-valid-crumb-was-included-in-the-request
```
This solution is SAFE to use

came along this issue when we changed jenkins to be accessible via reverse proxy.

There is an option in the "Configure Global Security" that "Enable proxy compatibility" This helped with my issue.
![](https://i.stack.imgur.com/zGlN6.png)

```