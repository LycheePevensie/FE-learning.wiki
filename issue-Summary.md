### 阿里电面
CSRF：  
[总结 XSS 与 CSRF 两种跨站攻击](https://blog.tonyseek.com/post/introduce-to-xss-and-csrf/)  
[Web 应用程序常见漏洞 CSRF 的入侵检测与防范](https://www.ibm.com/developerworks/cn/rational/r-cn-webcsrf/)

### 面试问题总结  
[前端面试](https://segmentfault.com/a/1190000008773981)    
### 面试  
**腾讯一面**  
1.浏览器工作原理  
2.Web安全,举例说明  
3.状态码  
4.同源:同端口,同域名,同协议  
5.对象继承  
6.ES6历史以及新特性有哪些?  
7.promise原理  
8.事件模型  
9.常见兼容性问题,列举(移动端/PC端)  
10.性能优化  　　　 
**腾讯二面（机试）**  
类似百度搜索的提示框，兼容各大浏览器，可用键盘控制.  
勉强憋了出来，但是挂掉了，犯了一些低级错误，显示经验不足．  
面试官建议多看书，多写组件  

**阿里一面**  
1.Ajax原理  
2.浏览器解析过程  
流程： 解析html以构建dom树->构建render树->布局render树->绘制render树  
参考文章  
3.垂直居中  
4.数据类型判断  
5.路由实现  
6.数据本地存储  
7.跨域 参考  
8.数据双向绑定单向绑定优缺点  
**阿里二面**  
1.无线性能优化(听都没听过)  
2.Tap事件,Touch  
3.数据存储  
**搜狐一面**  
1.Dom操作  
2.移动布局方案  
3.前后端协作  
4.原生Ajax实现过程  
**搜狐二面**  
1.单链表反转  
2.快排  
3.即时通信(除了Ajax和websocket)  
懵逼了 总结一下其他方式  
Comet技术：基于HTTP长连接的Web端实时通信技术  
SSE：服务器发送事件,使用长链接进行通讯  
4.服务器代理转发如何处理cookie(nginx)  
proxy_cookie_domain localhost example.org;  
proxy_cookie_domain ~\.([a-z]+\.[a-z]+)$ $1;   
proxy_cookie_path /one/ /;  
proxy_cookie_path / /two/;  
5.对象继承  
6.this  
7.rem布局的优缺点  
