Agent菜单负责接入agent的java项目的管理，目前仅支持agent的展示和删除。
# IAST javaagent接入方式
> 下载`iast-agent.jar`和`iast-engine.jar`，放在同一文件夹下

## Springboot
启动应用时，增加配置``
```
java -javaagent:/[path]/iast-agent.jar -Diast.app.name=default -jar [your_app].jar
```
## Tomcat
### Linux
在 tomcat/bin/catalina.sh，if [ "$1" = "debug" ]; 前面一行添加以下内容：
```
if [ "$1" = "start" -o "$1" = "run" ]; then
	JAVA_OPTS="-javaagent:/${CATALINA_HOME}/iast-agent.jar -Diast.app.name=default ${JAVA_OPTS}"
fi
```
### Windows
在 tomcat/bin/catalina.bat， :setArgs 后面一行添加以下内容：
```
if "%ACTION%" == "start" set JAVA_OPTS="-javaagent:%CATALINA_HOME%\iast-agent.jar -Diast.app.name=default" %JAVA_OPTS%
```
## JBoss
### Linux
进入 jboss/bin/standalone.sh，在 # Display our environment 前面一行添加如下内容：
```
JAVA_OPTS="-javaagent:/${JBOSS_HOME}/iast-agent.jar -Diast.app.name=default ${JAVA_OPTS}"
```
### Windows
在 jboss/bin/standalone.bat， :set JAVA_OPTS=-Dprogram.name=%PROGNAME% %JAVA_OPTS% 后面一行添加以下内容：
```
set JAVA_OPTS=-javaagent:%JBOSS_HOME%\iast-agent.jar -Diast.app.name=default %JAVA_OPTS%
```
## WebLogic
### Linux
进入对应服务域目录的 /bin/startWebLogic.sh，在 JAVA_OPTIONS="${SAVE_JAVA_OPTIONS}" 后面一行添加如下内容：
```
JAVA_OPTIONS="$JAVA_OPTIONS -javaagent:${DOMAIN_HOME}/iast-agent.jar -Diast.app.name=default"
```
### Windows
进入对应服务域目录的 /bin/startWebLogic.cmd，在 set CLASSPATH=%SAVE\_CLASSPATH% 后面一行添加如下内容：
```
set JAVA_OPTIONS=%JAVA_OPTIONS% -javaagent:"%DOMAIN_HOME%\iast-agent.jar -Diast.app.name=default"
```
 