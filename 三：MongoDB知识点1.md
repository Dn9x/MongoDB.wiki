这里开始记录一些MongoDB中常用的但是容易忽略的知识点。

## 1.ObjectId  
ObjectId是文档中_id的默认值。每台机器都会使用一个全局唯一的同种方法生成，这样是因为在分布式的数据库中做到唯一标示非常重要。  
ObjectId使用12字节的存储空间，是一个由24个16进制组成的字符串(每个字节可以存储两个十六进制数字)。  
ObjectId生成方式：
```
    0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11
        时间戳    |   机器     |  PID  |   计数器
```
时间戳：是从标准纪元开始的时间戳，单位为秒。所以如果想查看某条文档的插入时间也可以从这里入手。  
机器：机器这里表示的是主机的唯一标识符，通常是主机名的散列值。  
PID：当前进程的PID。
计数器： 这个是一个自动增加的计数器，确保相同进程每一秒产生的ObjectId不一样。一秒钟最多允许每个进程拥有256的3次方个不同的ObjectId(16 777 216个)。
  
  
  
## 2.同一局域网下连接别的MongoDB  
```
mongo some-host:port/database
```
也可以使用`--nodb`不连接任何的数据库，只是启动连接。  
  
  
      
## 3.查看帮助  
```
db.help();
```
这个可以查看数据库级别的帮助  
```
db.foo.help();
```
这个可以查看集合级别的帮助。  

如果想知道某个函数的使用。可以这样:  
```
> db.foo.save
function ( obj , opts ){
    if ( obj == null )
        throw "can't save a null";

    if ( typeof( obj ) == "number" || typeof( obj) == "string" )
        throw "can't save a number or string"

    if ( typeof( obj._id ) == "undefined" ){
        obj._id = new ObjectId();
        return this.insert( obj , opts );
    }
    else {
        return this.update( { _id : obj._id } , obj , Object.merge({ upsert:true }, opts));
    }
}
```
mongo就会列出这个函数的使用详情。
  
  
     
## 4.执行脚本  
有时候我们需要执行的代码比较复杂，那么可以把代码放到文件中，在用命令去执行。  
```
mongo script1.js script2.js script3.js
```
这样就会依次执行三个文件。  
脚本的位置是在shell运行时所处的目录中。

也可以在运行中加载脚本：  
```
> load("script1.js");
i am script1.js
```  
  
在脚本中可以访问db变量，以及其他的全局变量。然而有些变量需要使用某些函数进行使用。  
```
use foo              db.getSisterDB("foo");
show dbs             db.getMongo().getDBs();
show collections     db.getCollectionNames();
```
  
  
    

## 5.使用.mongorc.js文件  
如果某些操作需要启动shell的时候执行，那么可以把这些操作写到mongorc.js文件中。这个文件会在shell启动时执行，这个文件的位置在用户的主目录下。查看下我的这个文件和位置：  
```
MacBookPro:~ dn9x$ pwd
/Users/dn9x
MacBookPro:~ dn9x$ vim .mongorc.js 

内容：
print("Hello, Welcome Dn9x");
EDITOR="/usr/bin/vim";
~                         
```
这里有两行代码，第一行是启动时输出一句话，第二句是方便编辑代码的后面会说明。  
此文件的主要作用是可以创建一些自己的全局变量和重写一些比较危险的内置函数。比如把`dropDatabase`这样的函数重写，这样他们在执行的时候就不会真的被删除。   
```
var no = function(){
	print('Not on my watch.!');
};

//禁止删除数据库
db.dropDatabase = DB.prototype.dropDatabase = no;
```
这样当尝试删除数据库的时候就会提示提前设置的信息。   
如果在启动的时候添加`--norc`那么启动的时候就不会加载mongorc.js文件。  
  
  
        
## 6.使用prompt  
prompt可以定制显示的shell提示。可以将prompt设定成一个字符串或者是一个返回字符串的函数，如下：  
```
prompt = function(){
    if(typeof db == 'undefined'){
        return '(nodb)> ';
    }

    try{
        db.runCommand({getLastError:1});
    }catch(e){
        print(e);
    }

    return db+ '> ';
}
```
保存再mongorc.js文件中。重启连接。如下：  
```
MacBookPro:~ dn9x$ sudo mongo 192.168.10.21:27017
MongoDB shell version: 2.6.1
connecting to: 192.168.10.21:27017/test
Hello, Welcome Dn9x
test> 
test> 
test> 
test> show dbs;
admin  (empty)
local  0.078GB
test   0.453GB
test> use local
switched to db local
local> 
local> 
```
这里可以看到之前提示只是一个`>`,现在变成了数据库的名称在前面。  
   
  
         
## 7.编辑复合变量  
有时候我们需要在shell中执行一个比较长的命令，但是我们输入一半的时候发现中间某个字符错误了，这个时候为了方便，我们可以自定义一个编辑器用于编辑命令。我们可以在mongorc.js中添加如下命令：  
```
EDITOR="/usr/bin/vim";
```  
这里是vim, 保存之后重启连接，就可以在在编辑某个命令的时候使用此编辑器了，如下：  
```
local> var inserttwo = function(){}
local> edit inserttwo    //这里回车之后就可以在vim进行编辑命令
```  
  
  
        
## 8.集合命名注意事项  
如果某个集合的名称在创建的时候不小心加入了某些无效的或者关键字，那么查询的时候可以使用函数进行操作或者数组的方式进行操作。如下：  
```
test> db.getCollection("test.egone").find()
{ "_id" : ObjectId("5583b6c99e9543225aa3adff"), "x" : 1 }
{ "_id" : ObjectId("5583b6cf9e9543225aa3ae00"), "x" : true }
{ "_id" : ObjectId("5583b6d59e9543225aa3ae01"), "x" : "Jack" }
{ "_id" : ObjectId("5583d160a384f9d061a8d7f7"), "x" : 1, "y" : 2 }
{ "_id" : ObjectId("5583d16da384f9d061a8d7f8"), "y" : 2, "x" : 1 }
{ "_id" : ObjectId("558b5fd20784c75bb51f5413"), "x" : 2, "y" : 4 }
{ "_id" : ObjectId("558b61d00784c75bb51f5414"), "x" : 2, "d" : ISODate("2015-06-25T02:05:04.092Z") }
{ "_id" : ObjectId("558b64f70784c75bb51f5415"), "f" : function (){print('this is test')} }
test> 
或者
test> db["test.egone"].find()
{ "_id" : ObjectId("5583b6c99e9543225aa3adff"), "x" : 1 }
{ "_id" : ObjectId("5583b6cf9e9543225aa3ae00"), "x" : true }
{ "_id" : ObjectId("5583b6d59e9543225aa3ae01"), "x" : "Jack" }
{ "_id" : ObjectId("5583d160a384f9d061a8d7f7"), "x" : 1, "y" : 2 }
{ "_id" : ObjectId("5583d16da384f9d061a8d7f8"), "y" : 2, "x" : 1 }
{ "_id" : ObjectId("558b5fd20784c75bb51f5413"), "x" : 2, "y" : 4 }
{ "_id" : ObjectId("558b61d00784c75bb51f5414"), "x" : 2, "d" : ISODate("2015-06-25T02:05:04.092Z") }
{ "_id" : ObjectId("558b64f70784c75bb51f5415"), "f" : function (){print('this is test')} }
test> 
```
这样就比较方便进行操作。  
  
  
        
## 9.explain()使用  
使用explain函数可以查看执行命令的信息，如下：  
```
test> db["test.egone"].find().explain();
{
	"cursor" : "BasicCursor",
	"isMultiKey" : false,
	"n" : 8,
	"nscannedObjects" : 8,
	"nscanned" : 8,
	"nscannedObjectsAllPlans" : 8,
	"nscannedAllPlans" : 8,
	"scanAndOrder" : false,
	"indexOnly" : false,
	"nYields" : 0,
	"nChunkSkips" : 0,
	"millis" : 0,
	"server" : "WIN-01405271002:27017",
	"filterSet" : false
}
test> 
```
用此命令可以查看执行的语句执行过程。  
  
  
     
## 10.右平衡索引  
如果我们的索引是复合索引，比如：