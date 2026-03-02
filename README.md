# linkpay-nacos

## quick start
執行
```
cd nacos-docker
docker-compose -f example/standalone-derby.yaml up
(或docker-compose -f example/standalone-derby-mac.yaml up，要試一下)
```



# local執行流程
git clone https://github.com/alibaba/nacos.git --branch 2.2.3
cd nacos/
mvn -Prelease-nacos -Dmaven.test.skip=true clean install -U  
ls -al distribution/target/

// change the $version to your actual path
cd distribution/target/nacos-server-2.2.3/nacos/bin


修改conf目录下的application.properties文件。
设置其中的nacos.core.authca.plugin.nacos.token.secret.key值，详情可查看鉴权-自定义密钥.
注意，文档中的默认值SecretKey012345678901234567890123456789012345678901234567890123456789和VGhpc0lzTXlDdXN0b21TZWNyZXRLZXkwMTIzNDU2Nzg=为公开默认值，可用于临时测试，实际使用时请务必更换为自定义的其他有效值。


sh startup.sh -m standalone

sh shutdown.sh


http://127.0.0.1:8848/nacos/

cd nacos/distribution/target/nacos-server-2.2.3/nacos/bin
sh startup.sh -m standalone

# docker build流程

git clone --depth 1 https://github.com/nacos-group/nacos-docker.git --branch v2.3.0
如果是mac，要去docker compose裡面修改image成`image: nacos/nacos-server:${NACOS_VERSION}-slim`
執行
```
docker-compose -f example/standalone-derby.yaml up
```


# local建立docker流程