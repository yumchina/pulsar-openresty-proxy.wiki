## What's pulsar-openresty-proxy

Pulsar-openresty-proxy is a simple dynamic proxy and gateway server for accessing apache pulsar broker depended [OpenResty](http://openresty.org/cn/).

## How to build & install
- git clone code

- mave into code directory 

- configuration：default configuration file path is "/etc/orProxy/orProxy.json". See configuration file sample [pulsar-openresty-proxy config sample](https://github.com/yumchina/pulsar-openresty-proxy/wiki/Configuration-File-sample)

- create nginx/openresty log directory

   `sudo mkdir -p /var/log/orProxy `

- sudo make install
 
- 启动Pulsar OpenResty Proxy Server，使用orProxy start。[Pulsar Openresty Proxy Server命令说明](https://github.com/yumchina/pulsar-openresty-proxy/wiki/Pulsar-Openresty-Proxy-Command-Instruction)

- curl http://127.0.0.1/health/ping

当前，前面已经说明，pulsar-openresty-proxy 依赖于Openresty。所以在享受pulsar-openresty-proxy之前请先安装Openresty，后面我提供一个很好的安装例子，请参见[Openresty简易安装示例](https://github.com/yumchina/pulsar-openresty-proxy/wiki/How-to-install-openresty-for-pulsar-openresty-proxy)。
