报错内容：

* 传送此 webhook 时发生内部错误。
* 错误: Failed to open TCP connection to oapi.dingtalk.com:443 (execution expired`)


常规解发 去配置gitlab的出站请求[Gitlab配置webhook避坑指南&常见环境问题排查思路与思考总结](https://zhuanlan.zhihu.com/p/540353361)

***

后面发现问题点 容器内ping不通8.8.8.8

```
docker network inspect gitlab_default
[
    {
        "Name": "gitlab_default",
        "Id": "38161dd3caf19461fbefdb6550e992136c15962400b4e527ccba0dfa68dd32dd",
        "Created": "2025-06-18T02:36:04.906453382Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.22.0.0/16",
                    "Gateway": "172.22.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {
            "b980a70fe28ad034a63799188d1cbd2a22617541e29aee1a3e883ec5f000fd73": {
                "Name": "gitlab",
                "EndpointID": "7d49a30ad8d8e4bf52164d39ec95f0c15097204d33f16645af7273e9c305067b",
                "MacAddress": "02:42:ac:16:00:02",
                "IPv4Address": "172.22.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {},
        "Labels": {
            "com.docker.compose.network": "default",
            "com.docker.compose.project": "gitlab",
            "com.docker.compose.version": "2.22.0"
        }
    }
]

```

最后配置宿主机的路由
```
iptables -t nat -A POSTROUTING -s 172.22.0.0/16 ! -o docker0 -j MASQUERADE
```