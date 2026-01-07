nodejs是一个应用程序,是一款软件,可以运行js。

nodejs的作用:
1. 开发服务器应用
2. 开发工具类应用

3. 开发桌面端应用
通过框架electron来开发。

nodejs注意事项: nodejs中是不能使用BOM和DOM的API的,只能使用nodejs提供的API。
console和定时器是通用的。

在nodejs中,顶级对象为global,也可以通过globalThis来访问该顶级对象。

__dirname为一个 '全局变量'(且为字符串),该变量所保存的是 所在文件的所在目录的绝对路径 。
在使用fs模块操作文件时一般都是用这种。

__fliename同__dirname,也为一个'全局变量',该变量保存的是 当前文件的绝对路径 。

通过node运行js程序时需要在文件所在目录中打开终端,然后通过 node js文件 来运行js。 

nvm,即用于管理node版本的工具,方便切换不同版本的Node.js

在utf-8中,一个汉字占三个字节。


Buffer
Buffer,即缓冲区,是一个类似于Array的对象(具有一些属性,如length),用于表示固定长度的字节序列,即一段固定长度的内存空间,用于处理二进制数据。

Buffer的性质:
1. Buffer大小固定且无法调整
2. Buffer性能较好,可以直接对计算机内存进行操作
3. Buffer中每个元素的大小为1字节(除非为汉字)

Buffer的创建
1. alloc
语法规范: let 变量名=Buffer.alloc(具体字节,为数字)
用这种方法创建的Buffer每一个二进制位都会归0。

2. allocUnsafe
语法规范同上
用这种方法创建的Buffer可能会包含旧数据,因为其不会清空之前的旧数据。

3. from
语法规范: let变量名=Buffer.from(字符串\数组,字符串编码,如'ascii','uef-8')
里面的字符串会根据unicode编码表转换成数字存储到Buffer里面;数组则是直接根据数据来存储。
而若()里面的为数组,则使用Buffer中的toString方法可以把数组里面的数根据utf-8的编码转换为字符串。


Buffer类似于数组,所以可以通过数组的方式来读取。

注意: Buffer里面每个元素为1字节,即处理数字一共只有8位二进制数,即最大值为255,若数据超出,则会舍去超出的位数。



fsAPI(本接口需要用在集成终端中运行文件,而非直接运行)
fs即file system(文件系统),可以根硬盘进行交互,完成和文件及文件(不止txt)的相关操作。

下面的方法都需要导入fs模块, 即const 变量名=require('fs') ,再通过该变量名调用,一般命名为fs。
注意: const和var,let差不多,只不过表示的是常量,需要初始化和不可修改

在fs中,其相对路径参照的不是运行的代码所在的目录,而是命令行的工作目录。


fs写入文件
语法规范: 前面的变量名.writeFile(file,写入的数据,[选项配置],回调函数)
file为文件 相对/绝对 路径,若找不到,则会在路径中自动创建。
回调参数会被传入一个参数,若写入成功则为null,写入失败则会传入一个错误对象。

该方法为异步方法。
fs的同步写入文件函数为writeFileSync(),其参数和writeFile大体一致,除了无回调函数。

若想使用writeFile追加写入文件,则需要在选项配置那里加上{flag: 'a'}即可。


fs追加写入(若想多次写入,使用该方法)
appendFile()
其参数和writeFile一致,调用方法也一致。

同理,上述为异步写入方法,同步写入方法为appendFileSync(),返回读取的数据。

注意: 写入和追加写入时都支持转义字符。


fs文件读取
readFile() 
参数相较于writeFlie()只少了data,因为不需要数据写入。
其回调函数有两个参数err,data。
err和写入时一样,data则为读取的数据,可以直接log输出。

读取的内容为Buffer,需要用到Buffer的toString()方法,()里面为编码的方式,一般为utf-8,需加''。
注意: 若toString()不写编码方式,则无法输出;若读取的文件为视频等其他,则toString转换的信息为乱码(因为不为文字)。

同理,上述为异步方法,同步方法为~Sync() 不需要接收回调函数


fs流式写入(适合写入频率较高的文件或大文件)
1. 创建写入流对象
语法规范: const/var/let 变量名=fs.creatWriteStream('文件路径');

2. 创建了写入流对象以后,就可以通过上述变量的 write('写入内容') 方法来写入文件。
3. 关闭该通道(可有可无,在程序运行结束后自动会关闭)
语法规范: 写入流对象.close()

其实文件下载,软件安装,程序日志的编写其实都用到了文件的写入。
注意: 但需要持久性的保存数据时,才会用到文件写入。


fs流式读取(为一块一块地读取,用于读取和处理大文件)
1. 创建读取流对象
语法规范: const/var/let 变量名=fs.creatReadStream('文件路径');

2. 绑定一个data事件
语法规范: rs.on('data',chunk=> console.log(chunk))
chunk为回调函数的形参,可以改名,且输出的数据为Buffer,一次读取至多64KB的数据。

3. 在读取完以后,其还会触发end事件(自动触发,可以手动改写)
语法规范: rs.on('end',无参数回调函数)

若想通过 读取写入流 快速复制文件,只需要 写入流对象.pipe(读取流对象) 即可。


fs重命名并文件
rename(旧路径,改名后的新路径,err回调函数)
该方法中的err和写文件的err一样,且会重命名加移动文件。

同理,该方法为异步方法,同步方法为~Sync() ,无回调函数。


fs删除文件
1. unlink(删除的文件路径,err回调函数)
该方法中的err和写文件的err一样。

2. rm()
参数同上,但该方法可以删除文件夹,参数同下。

上面方法为异步方法,同步方法为~Sync() ,无回调函数。


fs文件夹操作
创建文件夹
mkdir(文件夹路径,[选项配置],err回调函数)
该方法中的err和读写文件的err一样。

若想递归创建,则选项配置里需加上{recursive: true},这样就可以一次创建多级目录。


文件夹读取
readdir(文件夹路径,err及data回调函数)
err及data回调函数和读取文件的回调函数一致,若文件夹路径为 ./ ， 则表示读取当前文件夹。

读取的data为数组,里面存储的是文件夹里面文件的名称。


文件夹删除
rmdir(文件夹路径,[选项配置],err回调函数)
该方法中的err和写文件的err一样。
注意: 若无选项配置,则该方法无法删除非空文件夹。

若想递归删除,则选项配置里需加上{recursive: true},这样就可以一次全部删除。


查看资源状态
stat(文件路径,err及data回调函数)
err及data回调函数和读取文件的回调函数一致。

其中的data有两个方法isFile(),isDirectory(),分别判断其是否为文件,文件夹,返回bool值。



path模块
该模块主要用来操作路径。

同样,在使用时,需要先导入path模块,导入方式同fs,一般命名为path。

拼接绝对路径(常用,linux中文件的分隔符为/)
resolve(当前目录的绝对路径一般为__dirname,文件相对于当前目录的路径)
该方法会把这两个路径拼接,形成规范的绝对路径


解析路径并返回对象
parse(文件路径)
该方法会返回当前文件的根目录,绝对路径,后缀名,文件名。



IP地址
IP地址本身就是一个数字标识,为一个32位的二进制数字,每8位一组,将每组转换成十进制以后,每组之间用 . 分隔,就形成了IPV4的地址,如192.168.1.3。

IP用于标识网络中的设备,实现设备之间的通信。

IP地址分为两类: 公网IP,私网IP,本地回环IP。
私网IP,也叫局域网IP,由于IPV4不够的缘故,所以只能把同时连接到一台路由器上的设备共享一个IP地址(也就是公网IP)。而路由器分配给每个设备的IP,就叫做私网IP,私网IP无法直接访问互联网。
192.168.0.0~192.168.255.255(使用较多)都属于私网IP。

公网IP,也叫广域网IP,可以直接访问互联网。
本地回环地址IP, 即 127.0.0.1~127.255.255.254,用设备访问这些IP地址都只能访问自身。


端口,即应用程序的数字标识,一台计算机一共有65536个端口(0~65535),一个应用程序可以使用一个或多个端口。
端口可以实现不同主机应用程序之间的通讯。


http(超文本传输协议,目前互联网应用最广泛的协议之一)
http对浏览器和服务器进行了约束。

浏览器向服务器发送的数据称之为请求,数据内容为请求报文;而浏览器给服务器返回的数据称之为响应,数据内容称之为响应报文。


http报文
实际上请求和响应报文本质上是字符串。

请求报文的结构
1. 请求行
即报文的第一行。
请求行一共由三部分组成: 请求方法,URL和http协议的版本号。
(1) 请求方法一共有四个: GET(用于获取数据), POST(用于提交数据), PUT/PATCH(用于更新数据，其中PUT是完全更新，即完全替换；PATCH是局部更新，即局部替换),DELETE(用于删除数据)
GET和POST用的最多,上述用途都是主要用途,不一定。

POST主要出现在form标签中的method为post和ajax的post请求。

POST和GET的区别
1. GET请求一般将参数放到URL后面,而POST请求则是将参数放到请求体当中(非绝对)
2. POST请求相对于GET安全一些,因为GET会将参数暴露在地址栏(被抓包后都会暴露)
3. GET请求有大小限制,一般为2K,POST则无大小限制

(2) URL,又叫统一资源定位符,也是一个字符串
URL由 协议名,主机名(可为域名或IP地址,可以定位网络中的计算机),端口号(有时可省略),路径(用于定位资源,用?与后面分隔),查询字符串(由字符串的键值对组成, &分隔,为对资源的描述)

其中路径分为相对路径和绝对路径,前面为 / 属于绝对路径,其会和当前网页除去路径和查找字符串的url拼接到一起再发送请求;若不写协议名,则会和当前web的协议名拼接到一起再发送请求。
./ 属于相对路径(参照当前路径),若到达根目录后仍去寻找上一级目录,则不会移动,也不会报错。

(3)http版本号,没什么好了解的。

2. 请求头
即报文的第二行到一个空行之前,称之为请求头。
由一系列的键值对组成,即 键: 值

3. 请求体
空行的后面的内容称之为请求体,内容格式及其灵活,可以设置任意内容。


响应报文的结构
与请求报文一致,分为响应行,响应头,响应体;响应体和响应体之间也存在空行。

(1) 响应行
响应行由http版本号,响应状态码,响应状态的描述组成。

响应状态码常见的有4个: 200(请求成功,描述为OK),403(禁止请求,描述为Forbidden),404(找不到资源,Not Found),500(服务器内部错误,Internal Server Error)。
其可以分类为由1,2,3,4,5开头的状态码:
1xx: 信息响应
2xx；成功响应
3xx: 重定向消息
4xx: 客户端错误响应
5xx: 服务端错误响应

(2) 响应头
也由一系列键值对组成

(3) 响应体
响应体的内容格式也非常灵活,常见的响应体格式有: html,css,js,图片,视频,JSON。
所以,要想发送网页,只需要将http的内容设置在响应体里面即可。


创建http服务
创建http服务,首先就要导入http模块,导入方式同fs,一般命名为http。

1. 创建服务对象
语法规范: const 变量名=http.creatServer()
这里的creatServer()可以接收一个实参,为回调函数,该函数有request和response两个形参,其中分别是封装了请求报文和响应报文的对象。
该函数会在接收到http请求后就会执行。


2. 监听端口,启动服务
语法规范: 服务对象.listen(端口号,回调函数)
回调函数会于服务启动成功后执行,无参数。

启动成功后,可以通过浏览器输入 本地回环IP+相应的端口号 来直接访问该服务器程序了。
在终端中输入 crtl+c 可以关闭服务。
在响应体中,如果有中文,会出现乱码,需要设置响应头中解决。

http协议的默认端口是80,https协议的默认端口为443,http服务开发常用端口有3000,8080,9000等。
使用协议的默认端口时,不需要端口号也能向服务器发送请求。


获取http请求报文(为request的方法和属性)
1. 请求方法
语法规范: request.method
获取http请求的请求方法,所有字母均大写!!!

2. 请求路径
语法规范: request.url
该属性只能获取路径以及查询字符串,无法获取url中的域名以及协议的内容。

3. 请求头
语法规范: request.header
为一个对象,所以若只想单独获取其中的一个值时,只需要在后面 .对应的属性名 即可


获取请求体
1. 声明一个变量为空字符串
2. 给request绑定一个data事件
request.on('data',chunk=>{
    上面的变量+=chunk;
})
这个chunk本质上是一个Buffer,在进行上述运算时会自动转换为字符串。

3. 给request绑定一个end事件,当可读流触发完以后便会触发该事件 
request.on('end',()=>{
    输出上面的变量
})
当请求方法为POST时就可以看到请求体了。


设置http响应报文(为response方法和属性)
1. 设置响应状态码
statusCode(默认为200)
语法规范: respond.statusCode = 数字

2. 设置响应状态的描述(很少用)
statusMessage
语法规范: respond.statusMessage=字符串

3. 设置响应头信息
setHeader('头名',头值)
可以用来写自定义的响应头。
setHeader('content-type','{mime类型};charset=utf-8') 可以解决响应体中中文乱码的问题,但仅限于html。
html不需要这句话也不会乱码,因为其meta标签已经设置好了,但响应头的优先级会更高!!!


4. 设置响应体
write('xx') / end('xx')
write('xx')也可以设置响应体,且可以多次调用。
end('xx') 该方法可以设置响应体,并结束响应,不能多次调用,每次执行回调函数时必须有且只有一个。
如果在write中设置了响应体,那么在end里面就不设置了。
设置响应体时传输的数据可以是Buffer,所以在fs读写文件时不需要进行转换。

注意: 但在响应体里面设置html等代码时,方法所用的需变为反引号(tab上面那个),可以通过fs来读写文件来设置响应体(重要!!!)。

网络资源加载的基本过程
不是一次请求,而是发送多个请求,分别请求html,图片,css等资源,且是并行请求。


URL对象,其中包含了协议名,密码,端口号文件路径等信息,便于我们获取请求的url。
构造方法: new URL('文件路径','协议名+网站名') / new URL('包含所有的网站名')
若想获取URL中的查询字符串,不能直接通过属性访问,而是通过其相应属性中的get方法来访问,即 url.searchParams.get('名')


当浏览器请求多个文件时,我们需要根据请求头url(可以通过request.url来获取),来区分请求并返回不同的文件。
由于request.url返回的是url对象(直接使用url的话css会失效),所以我们要这样, let {pathname}=new URL(request.url ,'协议名+网站名'),通过pathname来判断请求的文件。
注意: 若为html文件,则为 / ,其他的,则为 /+ html中的路径。
为了简化代码,只需要拼接__dirname和pathname即可,这样就可以省去大量的if-else。

静态资源和动态资源
静态资源是指内容长时间不发生改变的资源,如图片,视频,css等文件。
动态资源是指内容经常更新的资源,比如部分图片,搜索列表页面等。

http服务在哪个文件夹中寻找静态资源,哪个文件夹就是静态资源目录,也称之为网站根目录。
vscode中live-server的网站根目录就是当前vscode所打开的文件夹。


mime类型
mime类型,即媒体类型,是一种标准,用来表示文档,文件或字节流的性质和格式。
类型结构: [主类形]/[子类型]

在http服务中,我们可以通过设置响应头content-type来表明响应体的类型。
若为文本,则为 text/文件后缀 ,html,css,js都属于该类型。
若为视频,则为 video/文件后缀 ;若为图片,则为 image/文件后缀。

对于未知的类型,可以选择 application/octet-stream 类型,浏览器会对该响应体内容进行独立存储,也就是常见的下载系统。



模块化
将一个复杂的程序文件按照一定的规则拆分成多个文件的过程称之为模块化。
其中拆分出的每个文件就是一个模块,模块内部的数据是私有的,不过模块可以暴露内部数据使其他内部数据便于使用。

模块化项目在编码时是模块一个一个编码的。
模块化可以防止命名冲突,且程序高复用性,具有高维护性。

导入模块的方式和导入fs的方式一致,要先导入,才能使用其暴露的数据。
导入时,对于自己创建的模块,导入路径建议为相对路径,且不能省略 ./ 和 ../ ; nodejs内置模块则不需要 ./ 和 ../。

导入时,js和JSON文件可以不用写后缀,c/c++编写的node扩展文件也可以不写后缀(一般用不到)。
当js和JSON同名时,若不写后缀,则优先导入js文件;若导入其他类型的文件,会以js文件进行处理。


require导入自定义模块的流程
1. 相对路径转绝对路径
2. 缓存检测(查看之前是否加载过这个文件)
3. 读取文件代码
4. 包裹为一个函数并执行(可以通过arguments.callee.toString()得到该函数)
5. 缓存结果
6. 返回module.exports的值


模块暴露数据
模块暴露数据的方式有两种:
1. module.exports=value
2. exports.name=value

module.exports可以暴露任意的数据;方法2中的name为暴露出去的值的名称,可自定义。
若想同时暴露多个数据,可以暴露一个将所有数据汇集起来的对象;若只暴露了一个函数,则函数的调用名为require所赋予的变量名。

注意: 不能使用exports=value的形式暴露数据,因为exports和module之间存在 exports=module.exports={}
且require暴露的是module.exports的值,无法暴露修改的exports，所以不能使用。


导入文件夹
如果require导入的路径是一个文件夹,其会先检测文件夹下是否存在 package.json文件中main属性所对应的文件 ,存在即导入,不存在就会报错。
若main属性不存在或者package.json不存在,则会尝试导入文件夹下的 index.js/index.json 若未找到就会报错。



包(来自大佬所写)
包是一组特定工具的源码集合;而包管理工具,就是管理包的软件,可以对包进行下载安装,更新等操作。

常用的包管理工具: npm(最重要),yarn,cnpm。

npm为nodejs官方内置的包管理工具,且会在nodejs安装时自动安装。

npm初始化包,只需要在一个文件夹中打开终端,并运行npm init命令,并选择一系列选项即可。
注意: 包名不能为中文,大写,默认为文件夹的名称,所以文件夹名称也不能使用中文和大写;version要求以 x.x.x 的形式定义,x为数字。

package.json也可以手动创建。
使用npm --yes可以快速创建一个包。


npm安装其他包
其他包一般在网站当中去搜索,网址为 https://www.npmjs.com/

npm安装包只需要在已经初始化的包中打开终端,然后输入 npm i 包名[@指定版本] 即可下载,若包含[],则表示安装指定版本的包。
在安装时可以设置包 在开发和生产阶段(命令为 npm i -S 包名,为默认选项) 或 只在开发阶段使用(命令为 npm i -D 包名)。

因为在把项目上传到github时,我们不会将依赖包上传(防止过大),这时其他人克隆仓库时可以通过 npm i 命令一键安装所有依赖包。

安装网上中的包以后,安装的包就是我们所创建的包的一个依赖包,也可以称之为 所创建的包 依赖于下载的包。

在包中使用网上下载的包时只需要像导入node内置包导入即可,不需要写路径(这样是最好的,因为若当前目录下找不到,则会自动向上寻找,直至磁盘根目录)。

上述安装方法安装的包只能在局部包内使用,不能在文件夹外使用,这种安装叫做局部安装。
我们可以选择全局安装,即不受工作目录影响,即通过 npm i -g 包名 ,也不需要通过require来导入。
可以通过 npm root -g 来查看全局安装的包的所在目录。

通过全局安装安装nodemon后可以在命令行的任何位置运行nodemon命令,通过nodemon来运行js文件时,只要js文件发生变化,node服务就会自动重启。


npm删除包
通过 npm r 包名 可以在局部删除对应的包, npm r -g 包名  可以在全局删除对应的包。


npm配置命令别名
配置命令别名可以更加简单地执行命令,也就是配置package.json中的scripts属性。

配置好相应的命令以后,只需要使用 npm run 对应的别名 即可。
注意: 若命令别名为start,则可以省略run运行,一般用于启动项目;且npm run有自动寻找上级目录的特性。


cnpm
cnpm是淘宝构建的一个 npmjs.com 的一个完整镜像,也叫淘宝镜像,网址: https://npmmirror.com/
cnpm部署在国内,可以大大提升npm包的下载速度。

cnpm提供了一个全局工具包,操作命令和npm大致相同。

或者,我们也可以使用npm去配置淘宝镜像,通过工具配置来使npm配置为cnmp。
只需要通过npm全局安装nrm,通过 nrm ls 可以查看能够使用的仓库,只需要通过 nrm use 仓库名 即可更改下载的仓库。
通过npm config list 可以查看当前使用的仓库地址。


yarn
下载速度是上述管理工具中最快的,通过npm下载即可。

npm和yarn的选择主要是看公司项目的代码,若锁文件的为yarn.lock,则为yarn;若为package-lock.json,则为npm。
个人项目的话看个人喜欢即可。

注意: 包管理工具不要混合使用,否则可能会出现意外(重要!!!)

发表npm包时需要把镜像改为官方镜像(重要!!!)



express框架
express是一个web应用开发框架,也就是一个封装好的工具包,便于开发web应用。

express需要借助npm来进行安装,其包名就为express。

使用express时需要在导入后再创建一个应用对象,一般命名为app。
express在提供http服务时也要用到app.listen方法来监听端口。


路由
路由确定了应用程序如何相应客户端对特定端点的请求。

一个路由由三部分组成: 请求方法,路径和回调函数。
express提供了一系列的方法,可以很方便的使用路由。
语法规范: app.<请求方法,全小写>(路径,[err,data回调函数])
这里<>是不写的,即 app.get ,若请求方法为all,则表示所有的请求方法都可以访问;这里的回调函数类似于http的回调函数。
若路径为'*',则表示所有的路径,用来做404响应(写在最后)。


express提取请求报文
express模块兼容以前http模块的写法。

express的独有请求方法
path(类似于之前获取的pathname),query(获取查询字符串,为一个对象,其键值对为对象的属性和属性值),ip(获取客户端的ip地址)

get('头名') 可以获取到请求头的值。


express获取路由参数
路由参数,即URL路径中的参数。

在使用路由的方法中可以使用占位符,如app.get('/:id.html'),这个 :id 就表示占位符。
在express中,可以使用请求中的 params.和上面占位符一样的名字(除去:) 属性来获取上述占位符的具体信息。


express的响应设置
同理,其兼容原生http模块的写法。

express的独有响应方法
status(响应码,为数字), set('头名',头值) 设置响应头, send('响应体') 设置响应体,并结束响应。
注意: 以上方法支持链式操作,即 res.status().set().send()


下面的方法不能和end()混用,否则会失效!!!
1. redirect('url') 跳转相应,也叫重定向
当访问路由对应的路径时,会直接跳转到对应的网页,同时结束响应。

2. download(文件路径) 下载响应
当访问路由对应的路径时,会直接把所返回的附件下载,并结束响应。

3. json(JSON格式) json响应
当访问路由对应的路径时,会自动设置json的mime类型,并结束响应。

4. sendFile(文件路径) 可以直接响应文件
当访问路由对应的路径时,会响应对应的文件,并结束响应。

**send(),json()等都会直接结束接口的响应!**


中间件
其在本质上为回调函数,也称之为中间件函数,可以像路由的回调函数一样访问请求对象,响应对象。
中间件的作用是可以使用函数进行封装公共操作,从而简化代码。

中间件分为全局中间件和路由中间件。
全局中间件就是只要有请求发送到服务端,全局中间件的函数就会执行。
而路由中间件是只有当请求满足一定的规则的时候,路由中间件的函数才会执行。

全局中间件的使用方式:
1. 声明中间件函数
function 函数名(req,res,next) {
    函数体;
    next();  //一定要有,否则会报错!!!
}
其中req,res分别表示请求和响应,next则表示路由回调函数。
2. 使用中间件函数
express应用对象名.use(中间函数名)

这样就已经应用了全局中间件了。


局部中间件函数的声明和全局中间件函数的声明一致,但使用时要把该函数放在要使用的路由后面。
即 app.get(路径,局部中间件函数,req res回调函数),这里的局部中间件函数不需要()。

遇到对应的请求后,就会先执行局部中间件函数,若满足,则会继续执行后面的回调函数,若不满足,则会执行局部中间件的语句。


静态资源中间件的使用
即 app.use(express.static(文件夹路径)), 该中间件还会自动为我们设置content-type。
当浏览器发送请求之后,服务器就会根据静态资源中间件到该文件夹中再根据路径读取文件,然后响应相应内容,并结束响应,就不需要再去编辑有关静态资源的路由了。
注意: 这里的文件夹路径需要为绝对路径,否则会报错。

注意: 在使用静态资源中间件时,index.html时默认打开的资源;且若静态资源和路由规则同时匹配,那么谁先匹配谁相应(看代码的先后顺序)。
在开发中,路由一般响应动态资源,而静态资源中间件用来响应静态资源。
该方法只能访问包内部的文件夹,不能访问包外部的(重要!!!)

**在中间件中设置响应头的数据，可以被之后的路由规则所使用，本质上是中间件函数对req做了一些处理**


express获取请求体数据 body-parser
express可以使用body-parser包来处理请求体,body-parser需要通过npm来安装。

使用方法:
1. 导包
2. 将其作为路由中间件处理
var jsonParser = bodyParser.json() //解析JSON格式的请求体的中间件
var urlencodedParser = bodyParser.urlencoded({ extended: false }) //解析querystring格式请求体的中间件

3. 正确解析请求体以后,就可以通过 req(即请求).body 获取请求体的内容了
返回的是一个对象,其属性名为表单中的name,属性值为输入的内容。


防盗链
防盗链,即防止外部网址盗用本站资源,可以禁止除了指定域名外的其他网站使用该资源。
防盗链是通过请求头中的referer来实现的,所以要想实现防盗效果,只需要创建一个全局中间件函数,在里面检测referer的值即可。


路由模块化
需要在额外的文件中去创建路由对象, 即const router=express.Router()。
这里的router其实就相当于上述的app,在创建完router的路由后,只需要通过 module.exports=router 暴露即可。

通过require导入对应的路由后,只需要在主文件中 app.use([路由前缀 类似于路径],模块所赋予的变量) 即可。
路由前缀会给对应模块里面的路由路径在前面添加路由前缀,这样就不需要再更改模块路由里面的路由路径。


模板引擎
模板引擎是分离用户界面和应用数据的一种通用型技术,EJS就是一个高效的javascript的模板引擎,用来分离html和js(特指服务端的js)的。

在使用EJS时,首先需要下载ejs,也是用npm进行下载。
导入ejs的包所赋予的变量一般命名为ejs。

ejs的用法其实也就是jsp的写法,目前已经被优化了。


ejs列表渲染
ejs.render(`需要拼接的语句`,包含里面的变量所对应的值的对象)
在该方法中,变量要用<%= %>包括起来,render的第二个参数的中属性名要和第一个参数的中的变量名一致,属性值要和js中对应的变量名同名,若属性名和属性值相等可以只写属性名。

在需要拼接的语句中,同样可以使用循环
语法规范: <% 需要遍历的数组.forEach(item =>{ %> 重复拼接的内容 <% } )>


ejs条件渲染
同样,在render中使用
语法规范: <% if(condition){ %> 条件为真输出内容 <%}else{ %> 条件为假的内容<% } %>


express中使用ejs
1. 在express中使用ejs时,需要给应用对象设置模板引擎,即 app.set('view engine','ejs') 
2. 给应用对象设置模板文件(即具有模板语法性质的文件)的存放位置,即 app.set('views',文件路径)
3. 在存放位置中创建模板文件,后缀需为ejs
4. 通过res.render('后缀为ejs的文件名',对应属性的对象)来响应请求并结束响应。


express-generator
express-generator应用生成器工具可以快速创建一个应用的骨架。
需要用到npm的全局安装来安装该包名(就是express-generator)

安装后,可以通过 express -h来查看可用的操作。

这时,通过express -e 文件夹名称 可以在当前目录下创建该文件夹及其相应的骨架。
在文件夹中,由于对应的包还没下载,需要通过 npm i 一键下载。

在该文件夹中,实际运行的文件为bin中的www.js文件,但我们可以通过npm start直接运行(json已经设置好了),端口使用的是3000。


文件上传报文
文件上传其实也是发送http请求报文,同样express中也可以去批量处理文件的上传。

express处理需要用上额外的包formidable,通过npm下载。
具体操作和前面的大致一样,具体代码直接去复制粘贴即可。
文件上传并保存到服务器以后,需要服务器保存该文件的url,可以通过files的newFilename来获取文件名。


lowdb
该包是借助于JSON文件来实现数据库的功能,通过npm下载。
通过npm上的官网示例进行使用。

该包通过json文件来实现存储数据,删除数据。

此外，还需要安装文件适配器 lowdb/adapters/FileSync 或 lowdb/adapters/FileAsync，用于将数据存储到 JSON 文件中
使用方法:
1. 引入依赖
const Low = require('lowdb');
const FileSync = require('@lowdb/adapter-file-sync');

// 创建适配器并初始化数据库
const adapter = new FileSync('db.json');
const db = new Low(adapter);

2. 初始化数据库
db.defaults({ posts: [], user: {} }).write();

3. 插入数据
db.get('posts')
  .push({ id: 1, title: 'lowdb 入门' })
  .write();
这里的push为数组添加元素的方法,可以使用unshift等来进行更换  

4. 读取数据
db.get('posts').find({ id: 1 }).value();

5. 删除数据
db.get('posts').remove({ id: 1 }).write();

6.更新数据
db.get('posts').find({ id: 1 }).assign({ title: 'lowdb 更新' }).write();

上述方法中除去查询外最后一句都要加 .write()

核心功能
1. 轻量级：lowdb 不依赖任何外部数据库,仅通过 JSON 文件存储数据。
2. 链式操作: 支持类似 lodash 的链式操作,如 get、find、filter 等
3. 同步和异步: lowdb 支持同步和异步操作,通过 .read() 和 .write() 方法控制。
4. 易于扩展： 可以通过自定义适配器来支持其他存储方式



Mongodb
Mongodb是一个 基于分布式文件存储 的数据库(为noSQL的数据库),需要下载并安装,官网: https://www.mongodb.com/ 。

Mongodb的操作语法和js类似,更容易上手。

Mongodb的下载与安装(建议下载zip的,更为通用): 
1. 安装Mongodb: https://www.mongodb.com/download-center/community
2. 可以通过配置环境变量将Mongodb下载到d盘中,减少c盘占用。
3. 启动Mongodb: mongod --dbpath 数据的存储完整路径
4. 创建数据库: use test

我们可以通过mongodb中的mongod来启动服务,通过mongo来发送请求。
当看到waiting for connections时,说明服务已经启动(会返回数据库所使用的端口)。

注意: 服务端的窗口不能选中内容,否则服务会关闭。


Mongodb的基本概念:
1. 数据库(database): 数据库是Mongodb中最大的容器,可以包含多个集合(collection),每个集合包含多个文档(document),每个文档是一个json对象。数据库服务下可以创建多个数据库·。
2. 集合(collection): 集合是Mongodb中最小的容器,可以包含多个文档,每个文档是一个json对象,类似于js中存储对象的数组。
3. 文档(document): 文档是Mongodb中的最小单位,是一个json对象,可以包含多个字段,每个字段有值,类似于js中的对象。
4. 字段(field): 字段是文档中的最小单位,是一个键值对,键是字段名,值是字段值。
5. BSON: BSON(Binary JSON)是Mongodb的数据格式,是json的扩展,支持更多的数据类型,如二进制数据,日期等。 


一般情况下一个项目只使用一个数据库;一个集合会存储同一种类型的数据(也就是ts中的限定数据类型)。

启动mongodb服务也像http服务一样要占用端口,默认为27017。

Mongodb的使用:
启用mongod就启用了数据库，而给数据库发送请求需要通过mongo来发送请求。

以下是 MongoDB 的一些常用命令介绍，适用于在 `mongo` Shell 中操作数据库：

### 数据库相关
1. **查看所有数据库**：
   ```shell
   show dbs
   ```
2. **切换或创建数据库**：
   ```shell
   use 数据库名称
   ```
   - 如果数据库不存在，则会创建一个新数据库。

3. **删除当前所在的数据库**：
   ```shell
   db.dropDatabase()
   ```
4. **查看当前所在数据库**：
  ```shell
  db
  ```
---

### 集合相关
1. **查看当前数据库中的集合**：
   ```shell
   show collections
   ```
2. **创建集合**：
   ```shell
   db.createCollection("集合名")
   ```

3. **删除集合**：
   ```shell
   db.collectionName.drop()
   ```

4. **重命名集合**
  ```shell
  db.collectionName.renameCollection("新集合名")
  ```

---

### 文档增删改查
#### 插入文档
1. **插入单个文档**：
   ```shell
   db.collectionName.insertOne({ field1: value1, field2: value2 })
   ```
2. **插入多个文档**：
   ```shell
   db.collectionName.insertMany([{ field1: value1 }, { field2: value2 }])
   ```

#### 查询文档
1. **查询所有文档**：
   ```shell
   db.collectionName.find()
   ```
2. **条件查询**：
   ```shell
   db.collectionName.find({ field: value })
   ```
3. **带投影的查询（指定返回字段）**：
   ```shell
   db.collectionName.find({}, { field1: 1, field2: 0 })
   ```
   - `1` 表示显示该字段，`0` 表示不显示。

4. **排序、限制和跳过**：
   ```shell
   db.collectionName.find().sort({ field: 1 }).limit(5).skip(10)
   ```

#### 更新文档(update中若无$set，则会直接用新的对象覆盖符合条件的)
1. **更新单个文档**：
   ```shell
   db.collectionName.updateOne({ query:查询 }, { $set: { field: newValue } })
   ```
2. **更新多个文档**：
   ```shell
   db.collectionName.updateMany({ query:查询 }, { $set: { field: newValue } })
   ```

#### 删除文档
1. **删除单个文档**：
   ```shell
   db.collectionName.deleteOne({ query })
   ```
2. **删除多个文档**：
   ```shell
   db.collectionName.deleteMany({ query })
   ```

---

### 聚合操作
1. **聚合管道**：
   ```shell
   db.collectionName.aggregate([
     { $match: { field: value } },
     { $group: { _id: "$field", count: { $sum: 1 } } }
   ])
   ```

---

### 索引管理
1. **创建索引**：
   ```shell
   db.collectionName.createIndex({ field: 1 })
   ```
2. **查看索引**：
   ```shell
   db.collectionName.getIndexes()
   ```
3. **删除索引**：
   ```shell
   db.collectionName.dropIndex("indexName")
   ```

---

### 其他实用命令
1. **统计集合中文档数量**：
   ```shell
   db.collectionName.countDocuments()
   ```
2. **查看集合大小**：
   ```shell
   db.collectionName.stats()
   ```
---
Mongoose
### Mongoose 简介
这是一个npm包

Mongoose 是一个用于 MongoDB 的 **Node.js ODM（对象文档映射）库**，它提供了一种更结构化的方式来操作 MongoDB 数据库。MongoDB 本身是一个灵活的 NoSQL 数据库，但使用原始的 MongoDB 驱动程序进行开发时，缺乏类型检查和数据验证。而 Mongoose 弥补了这一缺陷，提供了强大的模式（Schema）支持、模型定义、数据校验、中间件等功能。

通过Mongoose，我们可以通过代码来操作数据库，而不是命令行。

**绑定事件**
Mongoose通过on()和once()来监听事件，但是once()方法触发监听事件时只会调用一次事件回调函数，若后续再次触发事件时不执行，on()方法则会触发多次。

**官网网址：https://mongoosejs.com/ ***
或者说可以直接通过npm下载。

---

## 🧱 核心概念

### 1. **连接数据库，用于导入**
```javascript

const mongoose = require('mongoose');
mongoose.connect('mongodb://localhost:27017/数据库名称', {
  useNewUrlParser: true,
  useUnifiedTopology: true
});
//这里若数据库不存在则会自动创建
```

- `mongoose.connect()`：用于连接 MongoDB 数据库。
- 建议始终添加 `useNewUrlParser` 和 `useUnifiedTopology` 选项以避免警告。

关闭连接 mongoose.connection.close()

--- 

### 2. **Schema（模式）**

Schema 定义了集合中文档的结构，包括字段名、类型、默认值、是否必填等。
用于创建文档的结构对象，即约束文档的属性以及属性值的类型。

```javascript
const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  age: Number,
  email: { type: String, unique: true },
  createdAt: { type: Date, default: Date.now }
});
```

- [type] 字段的数据类型（String、Number、Date、Boolean、ObjectID、Array 等）
- `required`: 是否为必填项
- `default`: 默认值
- `unique`: 唯一性约束，为bool值，且必须要重建集合才有效果（会自动创建唯一索引）

---

### 3. **Model（模型）**

模型是基于 Schema 编译出来的构造函数，用于对数据库执行增删改查操作。
创建模型时，会根据 Schema 定义的结构创建集合，并定义了操作数据库的接口。

```javascript
const User = mongoose.model('User', userSchema);
```

- 第一个参数 `'User'` 是集合名称（复数形式），对应 MongoDB 中的 `users` 集合(注意: 这里对应的是首字母小写，后面加s的集合)。
- 第二个参数是之前定义的 `userSchema`。

---

### 4. **Document（文档）**

文档是模型的一个实例，代表集合中的单条记录。

一般写在连接成功后的事件回调函数中，创建的对象里面的键名不一定非要满足schema里面的对象的

```javascript
const user = new User({ name: 'Tom', age: 25, email: 'tom@example.com' });
await user.save(); // 插入到数据库
```

---

## 🔁 增删改查操作（CRUD）

### ✅ 创建（Create）
```javascript
const user = new User({ name: 'Jerry', age: 30 });
await user.save();
```

### 🔍 查询（Read）
```javascript
// 查询所有用户
const users = await User.find([err,data回调函数]);

// 条件查询
const user = await User.findOne({ name: 'Tom' },[err,data回调函数]);

// 查询年龄大于 25 的用户
const users = await User.find({ age: { $gt: 25 } },[err,data回调函数]);

//根据mongodb的id查询
const user = await User.findById('用户id');
```

**个性化查询**
```javascript
//在查询到的对象中只返回包含对应的字段的对象，select中传入的对象的属性值为1表示包含，id_若不想要需单独设置为0
const users = await User.find().select({  name: 1, age: 1 })[.exec([err,data回调函数])];
//这样就从所有对象中提取出的只包含对应字段的对象，若不写select则返回所有对象


//数据排序，可以根据sort里面的属性来进行排序，其中sort值为-1表示降序，值为1表示升序
const users = await User.find().sort({ age: -1 })[.exec([err,data回调函数])];


//数据截取，共两个方法，skip和limit，其中skip表示跳过指定数量的文档，即移动指针到指定位置
// limit表示从当前位置(默认为1)开始返回指定数量的文档
const users = await User.find().skip(2).limit(2)[.exec([err,data回调函数])];

```

### 📝 更新（Update）
```javascript
// 更新第一个匹配的文档
await User.updateOne({ name: 'Tom' }, { $set: { age: 26 } }, [err,data回调函数]);

// 更新多个文档
await User.updateMany({ age: { $lt: 18 } }, { $set: { isMinor: true } });
```

### 🗑️ 删除（Delete）
```javascript
// 删除单个文档
await User.deleteOne({ name: 'Jerry' },[err,data回调函数]);

// 删除多个文档
await User.deleteMany({ age: { $lt: 18 }, [err,data回调函数] });
```

---

---
# 条件查询
Mongoose 支持多种条件查询且若要使用，都要在对应的后面加 : ，如age:{$ne: 18}，条件查询的关键字包括：
1. **$eq**：等于
2. **$ne**：不等于
3. **$gt**：大于
4. **$gte**：大于等于
5. **$lt**：小于
6. **$lte**：小于等于
7. **$in**：在给定列表中
8. **$nin**：不在给定列表中

9. **$regex**：正则匹配，可以通过 new RegExp(需要满足的要求) 创建正则对象使之符合，且该条件查询可以不写，直接在对应的键后面跟上正则对象即可

10. **$exists**：字段是否存在

11. **$or**：逻辑或，后面跟上多个条件，用[]装起来，如[{name: 18},{name: 20}]
12. **$and**：逻辑与，后面所跟的格式和or差不多

13. **$mod**：除数和余数
等
---


## ⚙️ 进阶功能

### 1. **中间件（Middleware）**
Mongoose 支持在执行某些操作前后插入逻辑，比如保存前处理密码加密。

```javascript
userSchema.pre('save', function(next) {
  if (this.isNew) {
    console.log('即将创建新用户');
  }
  next();
});
```

### 2. **静态方法 & 实例方法**
你可以在模型或文档上定义自定义方法：

```javascript
userSchema.methods.greet = function() {
  return `Hello, I'm ${this.name}`;
};

userSchema.statics.findByEmail = function(email) {
  return this.findOne({ email });
};
```

使用：
```javascript
const user = await User.findByEmail('tom@example.com');
console.log(user.greet());
```

### 3. **虚拟属性（Virtuals）**
不存储在数据库中，但在查询时可动态计算。

```javascript
userSchema.virtual('fullName').get(function () {
  return `${this.firstName} ${this.lastName}`;
});
```

启用虚拟属性需在 `toJSON` 或 `toObject` 中设置：
```javascript
userSchema.set('toJSON', { virtuals: true });
```

### 4. **Population（关联引用）**
Mongoose 支持通过 `ObjectId` 关联不同集合，并通过 `.populate()` 自动填充关联数据。

```javascript
const postSchema = new mongoose.Schema({
  title: String,
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
});

const Post = mongoose.model('Post', postSchema);

// 查询并填充作者信息
const post = await Post.findById(postId).populate('author');
```

#### 5. **mongoose模块化**
对于模块化开发，Mongoose 提供了 `mongoose.model()` 方法，将模型定义为模块的导出对象。

---
对于连接数据库模块的暴露模式，你可以将数据库连接逻辑封装到一个函数中，其中有两个参数(success, error)，这两个都为回调函数，success为数据库连接成功回调函数，error为数据库连接失败回调函数。

当其他模块想要使用的时候，只需要把对应的操作传入到success和error回调函数中即可。
---



---

## 📦 插件与扩展

Mongoose 支持插件系统，你可以使用社区插件（如 `mongoose-paginate-v2` 分页插件）来增强功能。

安装分页插件：
```bash
npm install mongoose-paginate-v2
```

使用：
```javascript
const mongoosePaginate = require('mongoose-paginate-v2');
userSchema.plugin(mongoosePaginate);

// 使用分页查询
const result = await User.paginate({}, { page: 1, limit: 10 });
```

---

## ✅ 优点总结

| 特性             | 描述 |
|------------------|------|
| **Schema 设计**   | 提供严格的结构定义，防止数据混乱 |
| **数据校验**      | 内置丰富的校验规则，确保数据合法性 |
| **模型化操作**    | 模型封装了常见数据库操作，代码更简洁 |
| **关联查询**      | 支持 populate，轻松实现跨集合查询 |
| **中间件机制**    | 支持 pre/post 钩子，方便业务逻辑扩展 |
| **插件生态丰富**  | 可扩展性强，社区活跃 |

---

## 📌 推荐场景

- 需要强类型约束的项目
- 需要复杂查询和关联的项目
- 团队协作开发，需要统一数据结构
- 使用 Node.js + Express 构建后端服务时

---

## 🧪 示例代码

```javascript
const mongoose = require('mongoose');

// 连接数据库
mongoose.connect('mongodb://localhost:27017/testdb');

// 定义 Schema
const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  age: Number
});

// 创建 Model
const User = mongoose.model('User', userSchema);

// 插入文档
async function createUser() {
  const user = new User({ name: 'Alice', age: 28 });
  await user.save();
  console.log('User saved:', user);
}

// 查询文档
async function getUsers() {
  const users = await User.find();
  console.log('All users:', users);
}

createUser().then(getUsers);
```

---

图形化管理mongodb工具

# Robo 3T 简介

Robo 3T（原名 Robomongo）是一款 **免费且开源的 MongoDB 图形化管理工具**，它为开发者提供了一个直观、易用的界面来操作和管理 MongoDB 数据库。通过 Robo 3T，用户可以轻松地连接数据库、执行查询、查看数据结构以及进行调试等操作。

---

## 🧰 主要功能

### 1. **连接管理**
- 支持创建多个连接配置，便于同时管理本地与远程 MongoDB 实例。
- 提供连接测试功能，确保连接信息正确性。
- 支持 SSL 加密连接和身份验证。

### 2. **数据库与集合浏览**
- 可视化展示数据库及其集合（collections）。
- 快速查看集合中的文档内容，支持 JSON 和表格形式显示。

### 3. **Shell 集成**
- 内置 MongoDB Shell，可以直接在图形界面中运行 MongoDB 命令。
- 支持自动补全和语法高亮，提升开发效率。

### 4. **查询构建器**
- 提供可视化的查询构建工具，无需手动编写复杂的查询语句。
- 支持条件筛选、排序、限制结果数量等常见操作。

### 5. **数据编辑**
- 支持直接对文档进行增删改查操作。
- 修改后可一键保存，方便快速调整数据。

### 6. **索引管理**
- 查看集合上的索引信息。
- 支持创建、删除和重建索引。

### 7. **性能监控**
- 提供基础的性能统计信息，帮助识别慢查询或瓶颈问题。

### 8. **导入/导出**
- 支持将数据导出为 JSON 或 BSON 文件。
- 也支持从文件导入数据到集合中。

---

## 🖥️ 用户界面

- **左侧导航栏**：列出所有已配置的连接、数据库及集合。
- **中间区域**：用于展示文档数据、执行命令或编辑内容。
- **底部 Shell 控制台**：可以输入并执行 MongoDB 命令。

---

## ✅ 使用场景

1. **开发调试**：快速查看和修改数据库中的数据。
2. **教学演示**：适合 MongoDB 初学者学习使用。
3. **小型项目管理**：对于不需要复杂权限控制的小型应用非常实用。
4. **临时数据分析**：快速分析 MongoDB 中的数据结构和内容。

---

## 📦 安装方式

- **官网下载**：[https://robomongo.org/](https://robomongo.org/)
- **支持平台**：
  - Windows
  - macOS
  - Linux (Ubuntu, Debian, CentOS)

安装过程简单，解压后即可运行。

---

## 🚀 优势总结

| 特性 | 描述 |
|------|------|
| **开源免费** | 社区驱动，无商业授权限制。 |
| **轻量级** | 占用资源少，启动速度快。 |
| **跨平台** | 支持主流操作系统。 |
| **集成 Shell** | 方便执行命令和脚本。 |
| **易于上手** | 直观的 UI 设计，适合初学者。 |

---

## ⚠️ 注意事项

- **不适用于大规模生产环境**：对于需要高级安全控制、集群管理和深度性能调优的企业级应用，建议使用 MongoDB Compass 或其他专业工具。
- **部分功能有限**：如没有内置的聚合管道可视化工具，需依赖 Shell 操作。

---

## 📸 示例描述

> **主界面**  
> - 左侧树状结构展示连接、数据库和集合。
> - 中间窗口展示当前选中集合的数据列表。
> - 底部是 MongoDB Shell 控制台，用于执行命令。

---

## 🔗 相关链接

- 官网: [https://robomongo.org/](https://robomongo.org/)
- GitHub 仓库: [https://github.com/Studio3T/robo3t](https://github.com/Studio3T/robo3t)
- 文档 & 教程: 可参考社区提供的指南和视频教程。

---

## 📝 总结

**Robo 3T 是一款非常适合初学者和中小型项目的 MongoDB 管理工具**。它提供了基本的数据库操作功能，并且拥有良好的用户体验。如果你正在寻找一个轻量级、易于使用的 MongoDB GUI 工具，Robo 3T 是一个不错的选择。
---
## 2. Navicat(付费)
付费，不说

**在将网页连接到数据库时，必须要先连接上才启动http服务器，否则会出很多的问题。**



# 接口（Interface）

在软件开发中，**接口** 是一种规范或契约，定义了组件之间如何进行交互。它可以存在于不同的上下文中，比如面向对象编程、网络通信、操作系统等。

以下是不同场景下“接口”的介绍：

---

## 1. **编程语言中的接口（如 Java、TypeScript）**

### 定义：
接口是一种抽象类型，声明了一组方法签名（没有具体实现），任何实现该接口的类都必须提供这些方法的具体实现。

#### 特点：
- 只描述行为，不包含实现。
- 类可以实现多个接口，达到多重继承的效果。
- 提高代码的可扩展性和解耦性。

#### 示例（Java）：
```java
public interface Animal {
    void makeSound(); // 方法声明
}

public class Dog implements Animal {
    public void makeSound() {
        System.out.println("Woof!");
    }
}
```

---
对于下面的接口，我们有几个接口测试工具可以使用
1. **Postman**
2. **apifox**
3. **apipost**

这些都可以用来测试接口

### 2. **Web API 接口（前后端交互）**

#### 定义：
Web API 是服务器暴露给客户端调用的一组接口，通常基于 HTTP 协议，返回 JSON 或 XML 格式的数据。


#### 特点：
- 常见方法：`GET`, `POST`, `PUT`, `DELETE`
- 使用 URL 定位资源（RESTful 风格）
- 支持跨平台、跨域访问

#### 示例（Node.js + Express）：
```javascript
app.get('/api/users', (req, res) => {
    res.json({ users: ['Alice', 'Bob'] });
});
```

#### 请求示例（前端 fetch）：
```javascript
fetch('/api/users')
  .then(res => res.json())
  .then(data => console.log(data));
```

---

### 3. **模块化编程中的接口（Node.js 模块）**

#### 定义：
模块通过 `module.exports` 或 `exports` 暴露对外提供的函数、变量或对象，其他模块通过 `require` 引入使用。

#### 示例：
```javascript
// utils.js
exports.add = function(a, b) {
    return a + b;
};

// main.js
const utils = require('./utils');
console.log(utils.add(2, 3)); // 输出 5
```

---

### 4. **数据库接口（如 MongoDB、Mongoose）**

#### 定义：
数据库接口是应用程序与数据库之间的交互方式，例如查询、插入、更新、删除操作。

#### 示例（Mongoose）：
```javascript
const User = mongoose.model('User', userSchema);

// 查询所有用户
User.find((err, users) => {
    if (err) throw err;
    console.log(users);
});
```

---

### 5. **系统级接口（如操作系统 API）**

#### 定义：
操作系统为应用程序提供的接口，用于访问底层资源，如文件系统、网络、硬件等。

#### 示例（Node.js 文件系统接口）：
```javascript
const fs = require('fs');

// 同步读取文件
const data = fs.readFileSync('file.txt', 'utf8');
console.log(data);
```

---

### 总结

| 场景 | 接口作用 | 示例 |
|------|----------|------|
| 面向对象编程 | 定义行为规范 | `interface Animal { void makeSound(); }` |
| Web API | 前后端数据交互 | `/api/users GET/POST/PUT/DELETE` |
| Node.js 模块 | 暴露和引入功能 | `module.exports`, `require()` |
| 数据库 | 数据增删改查 | `User.find()`, `db.collection.insertOne()` |
| 系统调用 | 访问底层资源 | `fs.readFile()`, `process.exit()` |


# RESTful API 介绍

REST（Representational State Transfer）是一种基于 HTTP 协议的 **软件架构风格**，用于设计网络应用之间的通信方式。它强调资源的表述性状态转移，并通过标准的 HTTP 方法进行操作。


为了能够快速搭建RESTful API，可以使用 json-server 快速搭建RESTful API。
通过 npm install json-server 安装json-server。

当使用json-server时，需要将json文件放在public文件夹下，然后使用json-server --watch public/db.json启动服务。

---

## 🧱 RESTful API 的核心概念

### 1. **资源（Resource）**
- 所有内容都应被抽象为“资源”，如用户、文章、订单等，且路径中不能有动词。
- 资源通过统一的 URL 进行标识。
- 示例：
  ```
  /api/users       // 用户资源
  /api/articles    // 文章资源
  ```

### 2. **HTTP 方法（动词）**
表示对资源的操作，通常使用以下方法：

| HTTP 方法 | 含义         | 示例                          |
|----------|--------------|-------------------------------|
| `GET`    | 获取资源     | `GET /api/users`              |
| `POST`   | 创建资源     | `POST /api/users`             |
| `PUT`    | 更新整个资源 | `PUT /api/users/1`            |
| `PATCH`  | 更新部分资源 | `PATCH /api/users/1`          |
| `DELETE` | 删除资源     | `DELETE /api/users/1`         |

后面所跟的数据，如 `/api/users/1` 中的 `1` 就是资源ID，也可以为查询参数。


### 3. **无状态（Stateless）**
- 每个请求都必须包含所有必要的信息，服务器不会保存客户端的状态。
- 客户端每次请求都独立于其他请求。

### 4. **统一接口（Uniform Interface）**
- 使用统一的 URL 格式和 HTTP 方法，确保接口的一致性和可预测性。

---

## 📡 RESTful API 设计规范

### 1. **URL 命名规范**
- 使用名词复数形式：`/users` 而不是 `/user`
- 使用小写字母，避免大小写混合
- 避免文件扩展名（如 [.json], `.xml`）

### 2. **资源嵌套（Nested Resources）**
- 表示资源之间的关系，例如用户下的文章：
  ```
  GET /api/users/1/articles
  ```

### 3. **查询参数（Query Parameters）**
- 用于过滤、排序、分页等：
  ```
  GET /api/users?role=admin&sort=name
  ```

### 4. **状态码（Status Code）**
- 返回标准的 HTTP 状态码，表示请求结果：

| 状态码 | 含义                         |
|--------|------------------------------|
| 200    | 成功                         |
| 201    | 创建成功                     |
| 204    | 成功但无返回内容             |
| 400    | 请求错误（参数不合法）       |
| 401    | 未授权                       |
| 403    | 禁止访问                     |
| 404    | 资源不存在                   |
| 500    | 服务器内部错误               |

### 5. **响应格式**
- 推荐使用 JSON 格式，结构清晰、易读：

```json
{
  "data": {
    "id": 1,
    "name": "Alice"
  },
  "status": "success",
  "message": "User fetched successfully"
}
```

---

## 📦 实现 RESTful API 的常见技术栈

| 技术栈 | 说明 |
|--------|------|
| Node.js + Express | 快速构建 RESTful API 的框架 |
| Python + Flask/Django | 简洁灵活的 Web 框架 |
| Java + Spring Boot | 强大的企业级 RESTful API 构建工具 |
| Ruby on Rails | 默认支持 RESTful 路由 |
| PHP + Laravel | 提供 RESTful 控制器和路由机制 |

---

## ✅ RESTful API 示例（Node.js + Express）

```javascript
const express = require('express');
const app = express();
app.use(express.json());

let users = [];

// 获取所有用户
app.get('/api/users', (req, res) => {
  res.status(200).json(users);
});

// 创建新用户
app.post('/api/users', (req, res) => {
  const newUser = req.body;
  users.push(newUser);
  res.status(201).json(newUser);
});

// 获取指定用户
app.get('/api/users/:id', (req, res) => {
  const id = req.params.id;
  const user = users.find(u => u.id === parseInt(id));
  if (!user) return res.status(404).json({ error: 'User not found' });
  res.status(200).json(user);
});

// 更新用户
app.put('/api/users/:id', (req, res) => {
  const id = req.params.id;
  const index = users.findIndex(u => u.id === parseInt(id));
  if (index === -1) return res.status(404).json({ error: 'User not found' });
  users[index] = req.body;
  res.status(200).json(users[index]);
});

// 删除用户
app.delete('/api/users/:id', (req, res) => {
  const id = req.params.id;
  users = users.filter(u => u.id !== parseInt(id));
  res.status(204).send();
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

---

## 🔐 RESTful API 安全性建议

1. **身份验证（Authentication）**
   - JWT（JSON Web Token）
   - OAuth 2.0
   - API Key

2. **权限控制（Authorization）**
   - RBAC（基于角色的访问控制）
   - ABAC（基于属性的访问控制）

3. **输入校验**
   - 对所有传入数据进行验证，防止 SQL 注入、XSS 攻击等

4. **速率限制（Rate Limiting）**
   - 限制单位时间内每个用户的请求次数

5. **日志与监控**
   - 记录请求日志，监控异常行为

---

## 📊 RESTful API 测试工具

| 工具 | 特点 |
|------|------|
| Postman | 图形化界面，支持测试、文档生成 |
| curl | 命令行工具，轻量高效 |
| Swagger/OpenAPI | 自动生成 API 文档和交互式 UI |
| Insomnia | 类似 Postman，支持团队协作 |
| Newman | Postman 的命令行版本，适合 CI/CD |

---

## 📈 RESTful API 最佳实践总结

| 实践项 | 描述 |
|--------|------|
| 使用复数名词 | `/users` 而不是 `/user` |
| 使用标准 HTTP 方法 | `GET`, `POST`, `PUT`, `DELETE` |
| 使用状态码 | 明确表示请求结果 |
| 使用 JSON | 统一的数据交换格式 |
| 分页支持 | 使用 `limit` 和 [offset]参数 |
| 错误处理 | 返回结构化的错误信息 |
| 版本控制 | `/api/v1/users` 防止接口变更影响旧客户端 |
| 缓存策略 | 使用 `ETag` 或 `Cache-Control` 减少重复请求 |
| 日志记录 | 监控和调试 API 行为 |

---

## 📚 参考资料

- [REST API Tutorial](https://restfulapi.net/)
- [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html)
- [OpenAPI Specification](https://swagger.io/specification/)
- [Express.js Documentation](https://expressjs.com/)
- [JWT.IO](https://jwt.io/)


# 会话控制
会话控制（Session Control）是 Web 开发中用于**跟踪和管理用户状态**的一种机制。由于 HTTP 协议本身是无状态（无法区分用户）的，每次请求之间都是独立的，服务器无法直接识别用户身份。因此，会话控制技术被引入来解决这个问题，对于和服务端的回合进行控制。

常见的会话控制技术包括：

1. **Cookie**
2. **Session**
3. **Token（如 JWT）**

---

## 1. Cookie

### 概念：
- Cookie 是由服务器发送给客户端的一小段数据（通常以键值对形式），存储在浏览器本地存储中，且cookie是根据域名来划分保存的。
- 客户端在后续请求中会自动将 Cookie 发送给服务器，从而实现状态保持。

### 特点：
- 存储在客户端（浏览器）
- 可设置过期时间
- 每次请求都会携带 Cookie，可能影响性能
- 可被篡改或窃取，安全性较低
- 浏览器发送请求时，会自动将当前域名下可用的cookie设置在请求头（请求头的名字也叫cookie）中


### 浏览器操作cookie
- 禁用所有cookie（不推荐）
- 删除cookie
- 查看cookie

**直接在浏览器中的设置中搜索cookie即可**

**可以通过安装cookie-parser中间件来查看cookie,通过npm下载，使用中间件来获取**


### 示例cookie操作（Node.js + Express）：
```js
// 设置cookie
res.cookie('username', 'Tom', { maxAge: 900000, httpOnly: true });
//其中第一个参数为cookie的名称，第二个参数为cookie的值，第三个参数为cookie的配置项，可以不写;其中我们可以通过配置项中的maxAge来设置cookie的过期时间，单位为毫秒；若不写则cookie在浏览器关闭的时候会被删除。

// 获取cookie
console.log(req.cookies);

// 删除cookie
res.clearCookie('username');
//其中clearCookie()方法用于删除指定名称的cookie。



```

---

## 2. Session

### 概念：
- Session 是一种服务器端的会话管理机制，保存在服务器中，用于存储访问的用户数据。
- 服务器为每个用户创建一个唯一的会话标识（session ID），并通过 Cookie 发送给客户端。
- 客户端每次请求时带上这个 session ID，服务器根据 ID 查找对应的用户状态信息，可以快速获取用户的当前信息。


**可以通过express-session中间件来使用，通过npm下载，同时还需要来连接数据库，通过数据库来生成独特的session ID，且便于查看**

### 特点：
- 数据存储在服务器，更安全
- 需要配合 Cookie 使用
- 适合需要较复杂状态管理的应用场景

### 示例（Node.js + Express）：
```js
const express = require('express');
const session = require('express-session');

app.use(session({
  name: 'sessionId' ,//cookie的name
  secret: 'secret-key', //密钥，用于加密和签名
  resave: false,  //是否每次请求都重新保存session
  saveUninitialized: true, //每次请求都设置一个cookie来保存sessionId，无痕模式用
  cookie: { secure: false } // 设置为 true 表示只在 HTTPS 下使用
}));

// 设置 session
req.session.user = { id: 1, name: 'Tom' };

// 获取 session
console.log(req.session.user);

// 销毁session
req.session.destroy(()=>{})
```

相较于cookie，session 更适合处理复杂状态，如用户信息、购物车、会话信息等，且session的安全程度更高。

---


## 3. Token（如 JWT）

### 概念：
- Token 是服务端生成并返回给http客户端的一串加密字符串，存储着用户信息
- Token 是一种无状态的身份验证机制。
- 用户登录后，服务器生成一个加密的 Token（如 JWT），返回给客户端。
- 客户端在后续请求中携带该 Token（通常放在 `Authorization` 请求头中），服务器通过解析 Token 来验证用户身份。

### 特点：
- 无状态，适合分布式系统
- 存储在客户端（通常为 localStorage 或 sessionStorage），服务端压力小
- 安全性高（签名机制防止篡改，CSRF就可以避免）
- 支持跨域
- 扩展性更强

### JWT（JSON Web Token）介绍

JWT（JSON Web Token）是一种**开放标准（RFC 7519）**，用于在网络应用之间安全地传输信息。它以紧凑的字符串格式封装数据，并通过数字签名确保数据的完整性和真实性，为目前最流行的跨域问题认证解决方案。

JWT 常用于身份验证和信息交换场景，尤其适合在 **前后端分离架构**、**微服务系统** 和 **OAuth2 认证流程** 中使用。

**通过npm i jsonwebtoken来安装**

---

#### 🔐 JWT 的基本结构

JWT 由三部分组成，每部分都是 Base64Url 编码的 JSON 对象：

```
header.payload.signature
```

##### 1. Header（头部）
描述令牌的元数据，包括使用的签名算法（如 `HS256`、`RS256`）和令牌类型（通常是 `JWT`）。

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

##### 2. Payload（负载 / 数据体）

包含实际要传输的数据（也称为声明 Claims），分为三种类型：

- **注册声明（Registered claims）**：预定义的字段，例如：
  - [iss](file://c:\Users\super\Desktop\computer\java\FirstGame\ui\movegame.iss)（issuer）：签发者
  - `exp`（expiration time）：过期时间戳
  - [sub](file://c:\Users\super\Desktop\computer\html\bootstrap-5.3.3-dist\bootstrap-5.3.3-dist\js\bootstrap.esm.js#L2945-L2945)（subject）：主题（通常为用户 ID）
  - `aud`（audience）：受众
  - `nbf`（not before）：生效时间戳
  - `iat`（issued at）：签发时间戳

- **公共声明（Public claims）**：自定义字段，用于业务需求。
- **私有声明（Private claims）**：双方约定的字段，不冲突即可。

示例：
```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "exp": 1516239022
}
```

##### 3. Signature（签名）

将 `header` 和 `payload` 使用 `header` 中指定的算法和密钥进行签名，防止数据被篡改。

最终 JWT 看起来像这样：

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImV4cCI6MTUxNjIzOTAyMn0.
HMACSHA256(base64UrlEncode(header)+'.'+base64UrlEncode(payload), secret_key)
```

---

#### 🧱 JWT 的工作流程

1. **客户端登录**
   - 用户输入用户名和密码。
   - 后端验证身份后生成一个 JWT，并返回给客户端。

2. **客户端存储**
   - 客户端将 JWT 存储在 `localStorage` 或 `sessionStorage` 中。

3. **后续请求**
   - 每次请求时，客户端在请求头中添加 `Authorization: Bearer <token>`。
   - 服务器解析并验证 JWT，确认用户身份。

4. **服务器验证**
   - 验证签名是否有效。
   - 检查是否过期（`exp` 字段）。
   - 获取用户信息并处理请求。

---

#### ✅ JWT 的优点

| 特性 | 描述 |
|------|------|
| **无状态** | 不依赖 Session，适合分布式系统 |
| **跨域支持** | 可用于前后端分离项目，无需 Cookie 共享问题 |
| **安全性高** | 使用签名机制，防止数据篡改 |
| **可扩展性强** | 支持自定义字段，灵活适用于各种业务场景 |

---

#### ❌ JWT 的缺点

| 问题 | 描述 |
|------|------|
| **无法主动注销** | Token 在有效期内无法强制失效，需配合黑名单机制 |
| **Token 过大** | 如果载荷内容过多，可能影响性能 |
| **安全性依赖密钥** | 密钥泄露会导致整个系统被攻破 |

---

#### 🛡️ JWT 的安全建议

| 建议 | 描述 |
|------|------|
| **使用 HTTPS** | 防止中间人攻击 |
| **设置合理过期时间** | 推荐结合 `refresh token` 实现长期登录 |
| **签名使用强密钥** | 使用高强度密钥（如 256 位） |
| **避免敏感信息** | JWT 是 Base64 编码，不是加密，不应包含敏感数据 |
| **加入黑名单（黑名单 Token）** | 避免 Token 被盗用后继续使用 |

---

#### 📦 JWT 的应用场景

| 场景 | 描述 |
|------|------|
| **身份认证** | 登录后返回 JWT，作为用户凭证 |
| **单点登录（SSO）** | 多个系统共享同一份身份信息 |
| **API 权限控制** | 根据 Token 中的字段判断用户权限 |
| **移动 App 认证** | 移动端无需维护 Session |
| **微服务通信** | 微服务之间传递身份信息 |

---

#### 🧪 JWT 示例（Node.js + Express）

```js
const jwt = require('jsonwebtoken');

// 签发 Token
const token = jwt.sign(
  {
    userId: '123456',
    username: 'john_doe'
  },//用户数据
  'your-secret-key', // 密钥
  { expiresIn: '1h' } // 设置过期时间
);

console.log(token);
// 输出类似：eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

// 验证 Token
try {
  const decoded = jwt.verify(token, 'your-secret-key',[err,data回调函数]);//第二个参数为参与加密的密钥
  console.log(decoded);
} catch (err) {
  console.error('Invalid token:', err.message);
}
```

---

#### 🧰 常见 JWT 库（Node.js）

| 库名 | 描述 |
|------|------|
| `jsonwebtoken` | 最常用的 JWT 库，支持签发与验证 |
| `express-jwt` | Express 中间件，自动验证 JWT |
| `passport-jwt` | Passport 集成 JWT 认证策略 |

---

#### 🔐 JWT 与 Session 的对比

| 对比项 | JWT | Session |
|--------|-----|----------|
| **存储位置** | 客户端（localStorage/sessionStorage） | 服务端（内存或数据库） |
| **状态管理** | 无状态 | 有状态 |
| **安全性** | 依赖签名，适合 HTTPS | 依赖 Cookie，容易受 CSRF 攻击 |
| **跨域支持** | 强，天然支持跨域 | 弱，需配置 CORS |
| **可扩展性** | 强，适合微服务 | 弱，Session 集群复杂 |
| **登出控制** | 需黑名单机制 | 可直接清除 Session |

---

#### 🔒 如何实现 JWT 的注销机制？

由于 JWT 是无状态的，不能像 Session 那样直接删除。以下是常见做法：

#### ✅ 使用黑名单（Token Blacklist）

1. 用户登出时，将该 Token 加入黑名单（如 Redis 缓存）。
2. 每次请求前检查 Token 是否在黑名单中。
3. 黑名单中的 Token 视为无效。

#### ✅ 使用短时效 Token + Refresh Token

- **Access Token**：短期有效（如 15 分钟），用于访问 API。
- **Refresh Token**：长期有效，用于获取新的 Access Token。
- 刷新时验证 Refresh Token 的有效性，并更新 Access Token。

---

#### 🔍 JWT 的调试工具

| 工具 | 功能 |
|------|------|
| [jwt.io](https://jwt.io/) | 在线解码、验证和生成 JWT |
| Postman | 发送带 JWT 的请求头 |
| Swagger/OpenAPI | 自动集成 JWT 认证测试 |
| Insomnia | 类似 Postman，支持 JWT 测试 |

---

#### 🧠 JWT 最佳实践

| 实践 | 描述 |
|------|------|
| **使用 HTTPS** | 所有 Token 传输都应在加密通道中完成 |
| **设置合理的过期时间** | 避免 Token 被长期利用 |
| **不要将敏感信息放入 JWT** | 因为 JWT 可被解码 |
| **使用刷新 Token 机制** | 避免频繁重新登录 |
| **黑名单 Token** | 控制已签发 Token 的生命周期 |
| **使用强密钥** | 避免暴力破解 |

---

#### 📚 参考资料

- [JWT 官方文档](https://jwt.io/)
- [RFC 7519](https://tools.ietf.org/html/rfc7519)
- [Express JWT Middleware](https://www.npmjs.com/package/express-jwt)
- [Passport JWT Strategy](http://www.passportjs.org/packages/passport-jwt/)

---

#### ✅ 总结

JWT 是一种轻量级、无状态的身份验证机制，广泛应用于现代 Web 开发中。它解决了传统 Session 的局限性，特别适合于：

- 前后端分离项目
- 微服务架构
- 单点登录系统
- 移动端 App

但也要注意其局限性，如无法主动销毁 Token，需要配合黑名单机制来增强安全性。

合理使用 JWT，可以提升系统的安全性和可扩展性。


---

## 4. 三者对比

| 技术   | 存储位置 | 是否无状态 | 安全性 | 适用场景 |
|--------|----------|------------|--------|-----------|
| Cookie | 客户端   | 否         | 中等   | 简单的状态管理 |
| Session | 服务端   | 否         | 高     | 登录、购物车等需持久化状态的场景 |
| Token  | 客户端   | 是         | 高     | 前后端分离、微服务、跨域认证 |

---

## 5. 安全建议

- Cookie 应设置 `HttpOnly` 和 `Secure` 属性，防止 XSS 和中间人攻击。
- Session 应设置合理的过期时间，并定期清理无效会话。
- Token 应使用 HTTPS 传输，并合理设置过期时间，避免长期有效。
- 使用刷新 Token（Refresh Token）机制延长登录有效期。

---

## 6. 实际应用场景

- **传统网站**：使用 Cookie + Session 实现登录状态保持。
- **前后端分离应用**：使用 JWT 实现无状态认证。
- **移动端 App**：使用 Token 实现用户登录与权限控制。

---

## 总结

会话控制是 Web 应用中不可或缺的一部分，选择合适的技术取决于具体需求：

- 如果是传统的 SSR 应用，推荐使用 **Session + Cookie**。
- 如果是前后端分离、微服务架构，推荐使用 **JWT**。
- 如果只是简单的状态记录，可以使用 **Cookie**。

合理使用这些技术，可以帮助你构建更安全、高效的 Web 应用。




# 网页安全
## CSRF（跨站请求伪造）介绍

CSRF（Cross-Site Request Forgery），即**跨站请求伪造**，是一种常见的网络攻击方式。攻击者通过伪装成用户向目标网站发送恶意请求，从而在用户不知情的情况下执行某些操作，例如转账、修改密码、删除数据等。

---

## 🔍 什么是 CSRF？

### 定义：
CSRF 是一种利用用户已登录的身份，在用户不知情的情况下，诱导用户访问一个恶意网页或点击某个链接，从而让浏览器自动向目标网站发送请求的攻击方式。

### 攻击原理：
1. 用户登录了一个网站 A，并保持登录状态（如使用 Cookie，因为此时浏览器中存储着对应的登陆状态）。
2. 用户在未退出网站 A 的情况下，访问了恶意网站 B。
3. 网站 B 中嵌入了指向网站 A 的请求（如表单提交、图片加载、AJAX 请求等）。
4. 浏览器自动携带网站 A 的 Cookie 发送请求，导致网站 A 认为是合法用户的操作。
5. 攻击成功，执行了非用户本意的操作（如转账、修改信息等）。

---

## 🧨 CSRF 攻击示例

假设有一个银行网站 `https://bank.com/transfer`，用于转账功能：

```html
<!-- 银行网站上的真实转账页面 -->
<form action="https://bank.com/transfer" method="POST">
  <input type="text" name="toAccount" value="1234567890" />
  <input type="number" name="amount" value="100" />
  <button type="submit">转账</button>
</form>
```

攻击者构造一个恶意网站 B：

```html
<!-- 恶意网站 -->
<img src="https://bank.com/transfer?toAccount=evilAccount&amount=1000" />
```

当用户在登录银行网站后访问这个恶意网站时，浏览器会自动带上银行的 Cookie，发起转账请求，造成资金损失。

---

## 🛡️ CSRF 的常见类型

| 类型 | 描述 |
|------|------|
| **GET 型 CSRF** | 利用 `<img>`、`<link>`、`<script>` 标签触发 GET 请求进行攻击 |
| **POST 型 CSRF** | 利用隐藏表单或 JavaScript 自动提交 POST 请求进行攻击 |
| **JSON CSRF** | 利用 `<form enctype="text/plain">` 或其他方式绕过 JSON 格式限制 |

---

## 🔐 如何防御 CSRF 攻击？

### ✅ 1. 使用 CSRF Token（最常用）
- 在每次请求中加入一个随机且不可预测的 token。
- 服务器验证该 token 是否匹配，防止伪造请求。

#### 示例（Node.js + Express）：
```js
const csrf = require('csurf');
const express = require('express');
const app = express();

const csrfProtection = csrf({ cookie: true });

app.use(express.urlencoded({ extended: false }));
app.use(csrfProtection);

app.get('/form', (req, res) => {
  res.send(` <form action="/process" method="POST"> 
              <input type="hidden" name="_csrf" value="${req.csrfToken()}" /> 
              <button type="submit">Submit</button> 
            </form>`);
});

app.post('/process', csrfProtection, (req, res) => {
  res.send('Form processed!');
});
```

---

### ✅ 2. SameSite Cookie 属性
设置 Cookie 的 `SameSite` 属性为 `Strict` 或 `Lax`，可以防止跨站请求携带 Cookie。

```http
Set-Cookie: sessionid=abc123; Path=/; Domain=example.com; Secure; HttpOnly; SameSite=Strict
```

- `SameSite=Strict`：仅允许同源请求携带 Cookie。
- `SameSite=Lax`：允许部分安全的跨站请求（如导航跳转）携带 Cookie。

---

### ✅ 3. 验证 Referer 和 Origin 头部
服务器端检查请求头中的 `Referer` 或 `Origin` 字段，确保请求来自可信来源。

```js
app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (!origin || !trustedOrigins.includes(origin)) {
    return res.status(403).send('Forbidden');
  }
  next();
});
```

---

### ✅ 4. 使用双重提交 Cookie
将 CSRF Token 同时存储在 Cookie 和请求头中，服务器同时验证两者是否一致。

```js
// 设置 Cookie
res.cookie('XSRF-TOKEN', csrfToken, { httpOnly: false });

// 前端在请求头中附加
fetch('/api/action', {
  method: 'POST',
  headers: {
    'X-XSRF-TOKEN': getCookie('XSRF-TOKEN')
  }
});
```

---

### ✅ 5. 使用一次性 Token（One-time Token）
每个请求生成一次性的 Token，服务器验证并作废，避免重复使用。

---

### ✅ 6. 使用 JWT + Token 替代 Cookie
前后端分离架构中，推荐使用 JWT 进行身份认证，前端将 Token 存储在 localStorage 中，而不是依赖 Cookie，避免自动携带问题。

---

## ⚠️ CSRF 的局限性与注意事项

| 项目 | 说明 |
|------|------|
| **需要用户登录状态** | CSRF 攻击依赖于用户处于登录状态 |
| **无法读取响应内容** | 因为浏览器同源策略，攻击者无法获取响应内容 |
| **不能窃取 Cookie** | CSRF 不是 XSS，不能直接窃取 Cookie，但能利用 Cookie 执行操作 |
| **不适用于无 Cookie 场景** | 如果使用 JWT，CSRF 的风险会大大降低 |

---

## 🧪 常见场景举例

| 场景 | 描述 |
|------|------|
| 社交平台点赞 | 诱导用户访问恶意页面，自动点赞 |
| 网银转账 | 引导用户访问恶意链接，完成非法转账 |
| 修改用户资料 | 自动更改用户邮箱、密码等关键信息 |
| 删除账号 | 在用户不知情的情况下注销账户 |

---

## 🧰 常用防护库 / 工具（Node.js）

| 库 | 功能 |
|----|------|
| [csurf](https://www.npmjs.com/package/csurf) | Express 的 CSRF 防护中间件 |
| [helmet](https://www.npmjs.com/package/helmet) | 提供 HTTP 安全头部设置，增强安全性 |
| [express-validator](https://www.npmjs.com/package/express-validator) | 请求参数校验，辅助防御 CSRF 表单攻击 |

---

## 📋 小结：CSRF 防御最佳实践

| 方法 | 描述 |
|------|------|
| **CSRF Token** | 最常用，有效防御各类 CSRF |
| **SameSite Cookie** | 防止跨域 Cookie 自动发送 |
| **Referer / Origin 校验** | 防止外部站点伪造请求 |
| **JWT + Token 管理** | 替代 Cookie，减少 CSRF 攻击面 |
| **验证码机制** | 关键操作（如支付、修改密码）添加验证码确认 |
| **登出机制完善** | 用户应能随时主动清除身份标识 |

---

## 📚 参考资料

- [OWASP CSRF 防御 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN Web Docs - CSRF](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/CORS_and_Credentials)
- [Express CSRF Protection](https://expressjs.com/en/resources/middleware/csurf.html)

---

## ✅ 总结

CSRF 是一种利用用户身份冒充其发起请求的攻击手段，虽然不会直接窃取敏感信息，但可能造成严重后果（如资金转移、信息篡改）。  
通过合理使用 **CSRF Token**、**SameSite Cookie**、**Origin 验证**、**JWT Token** 等技术，可以有效防范此类攻击。

对于现代 Web 开发，建议结合前后端配合，采用 Token 认证和严格的请求校验机制来构建更安全的应用。


XSS（Cross-Site Scripting，跨站脚本攻击）是一种常见的网络安全漏洞，攻击者通过向网页中注入恶意脚本，当其他用户浏览该页面时，这些脚本会在用户的浏览器上执行，从而实现非法操作。

---

## 🔍 XSS 的基本原理

1. 攻击者将恶意 JavaScript 代码插入到网页内容中（如评论、表单输入、URL 参数等）。
2. 当其他用户访问该页面时，浏览器无法区分恶意脚本和合法内容，于是自动执行了这段脚本。
3. 脚本可以窃取用户的 Cookie、Session ID、Token 等敏感信息，或者发起 CSRF 请求、重定向用户、篡改页面内容等。

---

## ⚠️ XSS 的危害

| 危害类型 | 描述 |
|----------|------|
| **窃取 Cookie / Session** | 获取用户身份标识，冒充用户进行操作。 |
| **钓鱼攻击** | 模仿登录页面，诱导用户输入账号密码。 |
| **页面篡改** | 修改网页内容，误导用户或传播虚假信息。 |
| **蠕虫传播** | 自动在社交平台上发布恶意链接，扩散攻击。 |
| **拒绝服务（DoS）** | 利用脚本使页面崩溃或资源耗尽。 |

---

## 🧨 XSS 的常见类型

### 1. **反射型 XSS（Reflected XSS）**
- 恶意脚本作为请求参数嵌入 URL 中，服务器未做处理直接返回给浏览器执行。
- 常见于搜索框、错误提示页面等。
- 示例：
  ```html
  http://example.com/search?q=<script>alert('xss')</script>
  ```

### 2. **存储型 XSS（Stored XSS）**
- 恶意脚本被存储在服务器数据库中，当其他用户访问该内容时被加载执行。
- 常见于论坛、博客评论、用户资料等。
- 示例：
  - 用户提交一条包含 `<script>` 标签的评论。
  - 其他用户查看评论时触发脚本。

### 3. **DOM 型 XSS（Document Object Model XSS）**
- 漏洞出现在前端 JavaScript 代码中，不经过服务器端。
- 通过修改 DOM 触发恶意脚本执行。
- 示例：
  ```javascript
  document.write(location.hash);
  ```
  若 URL 是 `http://example.com/#<script>alert(1)</script>`，则会执行脚本。

---

## 🛡️ 如何防御 XSS？

### ✅ 1. 对输入内容进行转义（Escaping）
- 将特殊字符（如 `<`, `>`, `&`）转换为 HTML 实体。
- 示例（Node.js / Express）：
  ```js
  const escape = require('escape-html');
  app.get('/search', (req, res) => {
    const query = escape(req.query.q);
    res.send(`<p>You searched: ${query}</p>`);
  });
  ```

### ✅ 2. 使用 Content Security Policy（CSP）
- 设置 HTTP 响应头 `Content-Security-Policy`，限制页面只能加载指定来源的脚本。
- 示例：
  ```http
  Content-Security-Policy: script-src 'self';
  ```
  这样外部脚本将无法执行。

### ✅ 3. 设置 Cookie 属性
- 给 Cookie 添加 `HttpOnly` 属性，防止 JavaScript 访问 Cookie。
  ```js
  res.cookie('session', 'abc123', { httpOnly: true });
  ```

### ✅ 4. 输入校验与过滤
- 对所有用户输入进行合法性检查，过滤掉 `<script>`、`onerror` 等危险关键字。
- 可使用库如 [DOMPurify](https://github.com/cure53/DOMPurify) 来清理 HTML 内容。

### ✅ 5. 使用框架内置机制
- React、Vue 等现代前端框架默认对模板中的变量进行转义，避免直接执行 HTML。
- 不要使用 `dangerouslySetInnerHTML` 或 `v-html` 等危险方法渲染用户输入。

---

## 🧰 开发建议

| 场景 | 建议 |
|------|------|
| **后端开发** | 所有输出到 HTML、JS、CSS 中的内容都必须转义。 |
| **前端开发** | 避免使用 `eval()`、`innerHTML`、`document.write()` 等危险函数。 |
| **安全审计** | 定期使用工具（如 OWASP ZAP、Burp Suite）扫描 XSS 漏洞。 |
| **日志监控** | 监控异常请求，发现潜在 XSS 攻击行为。 |

---

## 📌 总结

XSS 是一种利用用户信任执行恶意脚本的攻击方式，具有高度隐蔽性和破坏性。开发者应从输入验证、输出转义、CSP 设置等多个层面进行防护，确保 Web 应用的安全性。

### 关键防护措施总结：

| 方法 | 说明 |
|------|------|
| 输入转义 | 对所有用户输入进行 HTML/JS 转义 |
| CSP 策略 | 限制脚本来源，阻止内联脚本执行 |
| Cookie 安全 | 设置 `HttpOnly` 和 `Secure` 属性 |
| 前端框架保护 | 使用 React/Vue 等框架自带的防 XSS 机制 |
| 定期检测 | 使用自动化工具扫描 XSS 漏洞 |

---

## 📚 参考资料

- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN Web Docs - XSS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/CORS_and_Credentials)
- [Content Security Policy (CSP)](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Content-Security-Policy)

---


# DNS
在地址栏输入域名后，浏览器会进行DNS 查询（先到hosts文件里面查询），将域名解析为 IP 地址，该请求会发送到DNS服务器，DNS服务器会返回IP地址给浏览器。

可以通过 ipconfig /all 命令查看当前计算机的DNS服务器。
hosts 文件也可以设置域名和IP的映射关系，在发送请求前可以通过文件获取域名的ip地址。

**对于上传到github上,.gitignore文件只需要在里面写上需要忽略的文件夹或者文件的路径即可**











