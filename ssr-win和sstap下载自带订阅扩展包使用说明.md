# ssr-win和sstap下载自带订阅扩展包
##### 1. 请先备份网站目录，然后把文件夹里的东西覆盖到网站目录下
##### 2. 开启php的system函数
##### 3. `yum install zip -y`或者`apt-get install zip -y`
##### 4. `chmod -R 777 网站目录/public/downloads`
##### 5. 修改文件`/config/route.php`
在
```php
$app->group('/user', function () {
```
下添加
```php
$this->get('/getpcclient', 'App\Controllers\ClientController:getpcclient');
$this->get('/getsstap', 'App\Controllers\ClientController:getsstap');
```