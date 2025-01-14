# 部署
> 版本要求：
>
> jdk 大于1.8
## docker部署
```
git clone https://github.com/keven1z/simpleIAST.git
cd ./simpleIAST/docker/
docker-compose up -d
```
# 访问
> 前端端口: 8443
>
> 后端端口: 81
>
> 数据库端口: 33060
>
> redis端口: 63790

访问地址： **http://[your_ip]:8443/** 
默认用户：admin，默认密码:123456
# 接入agent
点击右上角【添加Agent】
<img width="1857" alt="image" src="https://github.com/user-attachments/assets/441a927f-638d-4ebc-bb58-f7a1bd759084" />

下载`iast-agent.jar`,`iast-engine.jar`，**放在同一目录**。
## 跟随应用启动运行
```
java -javaagent:iast-agent.jar -jar [app.jar] 
```
应用启动完成attach方式运行
## attach方式安装agent
```
java -jar iast-engine.jar -m install -p [pid] 
```
> 卸载agent命令:` java -jar iast-engine.jar -m uninstall -p [pid]`
 