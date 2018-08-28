### 1. 请先备份网站目录，然后把文件夹里的东西覆盖到网站目录下
### 2. 开启php的system函数
### 3. `yum install zip -y`或者`apt-get install zip -y`
### 4. `chmod -R 777 网站目录/public/downloads`
### 5. 修改文件`/config/route.php`
在
`$app->group('/user', function () {`
下添加

`$this->get('/getpcclient', 'App\Controllers\ClientController:getpcclient');`

`$this->get('/getsstap', 'App\Controllers\ClientController:getsstap');`
### 6. 修改下载地址
ssrwin:
`/user/getssrwin`

sstap"
`/user/getsstap`