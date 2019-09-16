## What's pulsar-openresty-proxy

Pulsar-openresty-proxy is a simple dynamic proxy and gateway server for accessing apache pulsar broker depended [OpenResty](http://openresty.org/cn/).

## How to build & install
- git clone code

- mave into code directory 

- configuration：default configuration file path is "/etc/orProxy/orProxy.json". See configuration file sample [pulsar-openresty-proxy config sample](https://github.com/yumchina/pulsar-openresty-proxy/wiki/Configuration-File-sample)

- create nginx/openresty log directory

   `sudo mkdir -p /var/log/orProxy `

- sudo make install
 
- Starting Pulsar OpenResty Proxy Server，Using orProxy start。[Pulsar Openresty Proxy Server CLI Tools](https://github.com/yumchina/pulsar-openresty-proxy/wiki/Pulsar-Openresty-Proxy-Command-Instruction)

- Using 'curl http://127.0.0.1/health/ping' for orProxy healthy checking 

Of cause，As mentioned before，pulsar-openresty-proxy is depended on Openresty. So we must install Openresty service first.Please see [Openresty installing sample](https://github.com/yumchina/pulsar-openresty-proxy/wiki/How-to-install-openresty-for-pulsar-openresty-proxy)。
