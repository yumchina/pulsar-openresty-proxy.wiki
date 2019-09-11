#### 0. 安装前，您必须将这些库 perl 5.6.1+, libpcre, libssl安装到你的系统中

Mac OSX：
brew update
brew install pcre openssl

CentOS：
yum install pcre-devel openssl-devel gcc


**注意事项： 如果不能访问外网的话， 请配置内部Yum Repo。 如/etc/yum.repos.d/修改Centos-Base.repo文件**

#### 1. download openresty tar 建议openresty-1.11.2.3.tar.gz 

`wget https://openresty.org/download/openresty-1.11.2.3.tar.gz`

#### 2. unpack tar

`tar -xzvf openresty-VERSION.tar.gz  `

其中VERSION替换成 OpenResty的版本号, 比如 1.11.2.3其中VERSION

#### 3. cd unpack directory

cd openresty-VERSION/

#### 4. configure 

Mac OSX：
```
./configure --prefix=/usr/local/openresty/ \
--with-cc-opt="-I/usr/local/opt/openssl/include/ -I/usr/local/opt/pcre/include/" \
--with-ld-opt="-L/usr/local/opt/openssl/lib/ -L/usr/local/opt/pcre/lib/" \
--with-luajit \
--without-http_redis2_module \
--with-http_iconv_module \
--with-pcre-jit \
--with-ipv6 \
--with-http_realip_module \
--with-http_ssl_module \
--with-http_stub_status_module \
--with-http_v2_module
```

Cent OS：
```
./configure --prefix=/usr/local/openresty/ \
--with-luajit \
--without-http_redis2_module \
--with-http_iconv_module \
--with-pcre-jit \
--with-ipv6 \
--with-http_realip_module \
--with-http_ssl_module \
--with-http_stub_status_module \
--with-http_v2_module 
```
#### 5. make -j2

#### 6. make install

#### 7. set soft link

```

ln -s /usr/local/openresty/bin/resty /usr/local/bin/resty
ln -s /usr/local/openresty/bin/openresty /usr/local/bin/openresty
ln -s /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx

```


#### 8. testing nginx & resty

nginx -v

`nginx version: openresty/1.11.2.3`

openresty -v

`nginx version: openresty/1.11.2.3`

resty -v

```
resty 0.17
nginx version: openresty/1.11.2.3
built by gcc 4.4.7 20120313 (Red Hat 4.4.7-18) (GCC) 
built with OpenSSL 1.0.1e-fips 11 Feb 2013
TLS SNI support enabled
configure arguments: --prefix=/usr/local/openresty//nginx --with-cc-opt=-O2 --add-module=../ngx_devel_kit-0.3.0 --add-module=../iconv-nginx-module-0.14 --add-module=../echo-nginx-module-0.60 --add-module=../xss-nginx-module-0.05 --add-module=../ngx_coolkit-0.2rc3 --add-module=../set-misc-nginx-module-0.31 --add-module=../form-input-nginx-module-0.12 --add-module=../encrypted-session-nginx-module-0.06 --add-module=../srcache-nginx-module-0.31 --add-module=../ngx_lua-0.10.8 --add-module=../ngx_lua_upstream-0.06 --add-module=../headers-more-nginx-module-0.32 --add-module=../array-var-nginx-module-0.05 --add-module=../memc-nginx-module-0.18 --add-module=../redis-nginx-module-0.3.7 --add-module=../rds-json-nginx-module-0.14 --add-module=../rds-csv-nginx-module-0.07 --with-ld-opt=-Wl,-rpath,/usr/local/openresty/luajit/lib --with-pcre-jit --with-ipv6 --with-http_realip_module --with-http_ssl_module --with-http_stub_status_module --with-http_v2_module
```

#### 9. install luafilesystem

##### 通过luarocks安装luafielsystem

(luarocks is lua package management tool just like gradle for java)

- donwload luarocks 2.4.4(version < 3.0.0)
 参见https://github.com/luarocks/luarocks/wiki/Release-history下载
- tar zxpf luarocks-2.4.4.tar.gz
- cd 你的下载目录/luarocks-2.4.4
- configure

` ./configure --prefix="/usr/local/openresty/luajit" --with-lua="/usr/local/openresty/luajit" --lua-suffix=jit  --with-lua-include="/usr/local/openresty/luajit/include/luajit-2.1" --with-lua-lib="/usr/local/openresty/luajit/lib/"`

- build and install

`make build `

`sudo make install`

- ln -s /usr/local/openresty/luajit/bin/luarocks /usr/local/bin/luarocks

-  testing luarocks

` luarocks`

- 通过luarocks安装 luafilesystem（Pulsar Openresty Proxy Server需要使用）

`luarocks install luafilesystem`

##### 源码编译安装
**注意事项： 如果不能访问外网的话，请编译安装luafilesystem, 见luafilesystem github下载， 然后修改config文件， make && make install，这个时候就不需要按照luarocks****

- download luafilesytem，使用最新release版本即可，[Github地址](https://github.com/keplerproject/luafilesystem/releases/tag/v1_7_0_2)
- 修改config文件

```
# Installation directories

# Default installation prefix
PREFIX=/usr/local/openresty/luajit 修改这行

# System's libraries directory (where binary libraries are installed)
LUA_LIBDIR= $(PREFIX)/lib/lua/5.1

# Lua includes directory
LUA_INC += -I$(PREFIX)/include/luajit-2.1/ 修改这行

# OS dependent
LIB_OPTION= -shared #for Linux
#LIB_OPTION= -bundle -undefined dynamic_lookup #for MacOS X

LIBNAME= $T.so.$V

# Compilation directives
WARN= -O2 -Wall -fPIC -W -Waggregate-return -Wcast-align -Wmissing-prototypes -Wnested-externs -Wshadow -Wwrite-strings -pedantic
INCS= $(LUA_INC)
CFLAGS= $(WARN) $(INCS)
CC= gcc

# $Id: config,v 1.21 2007/10/27 22:42:32 carregal Exp $
```

- make && make install

##### 测试luafilesystem

- testing luafilesystem

`resty -e "require 'lfs'"`