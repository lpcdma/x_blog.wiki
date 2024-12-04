###  Win10中文乱码
1. help->Edit Custom VM Options
    当前打开的配置文件-Dfile.encoding=UTF-8
2. 文件编码file encodeing
3. gradle文件修改
```
tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
}
```
4. java compiler编码
File->Settings->Build,Execution,Deployment -> Compiler -> Java Compiler
```-encoding utf-8```