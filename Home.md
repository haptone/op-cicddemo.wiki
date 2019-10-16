Welcome to the op-cicddemo wiki!
## nodejs配置
{项目名:opcicddem}  {应用名:nodejsdemo}  {构建物目录:dist}
项目代码地址: https://code.aliyun.com/tiananop/op-cicddemo.git  
### {项目名}-{应用名}.release
```shell
# 构建打包使用的打包文件，{构建物目录:dist}
build.output={构建物目录:dist}
```

### build.sh构建脚本
```shell
# 无需改动,需改动package.json、config从而适配此命令
# 构建命令: npm run build:${PACKAGE_LABEL},即:
# npm run build:uat
# npm run build:prod
```
### package.json构建脚本
```json
    "build:uat": "cross-env SERVER_ENV=UAT npm run build",
    "build:prod": "cross-env SERVER_ENV=PROD npm run build",
```
### 其它
nodejs/vue config部分实现方案较多，文档未写此部分，只要满足使用命令"npm run build:uat"成功编译代码即可在云效平台成功构建。
