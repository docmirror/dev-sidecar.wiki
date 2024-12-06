> 注：文档Wiki还在完善中，敬请期待更多内容。

> 说明：以下文档均以最新版本进行编写，请下载最新版DS后，再参考以下文档使用！

# 一、功能说明：

## 1、`加速服务`使用说明：

1. 启动代理服务

2. 根证书使用说明：
    1. [为什么需要安装根证书这么高风险性的步骤](https://github.com/docmirror/dev-sidecar/blob/master/doc/caroot.md)

3. 拦截功能使用和配置说明：
    1. 请求拦截器：
        1. OPTIONS请求拦截器（options，请求拦截优先级：101）
        2. 快速成功拦截器（success，请求拦截优先级：102，响应：200）
        3. 快速失败拦截器（abort，请求拦截优先级：103，响应：403）
        4. 缓存请求拦截器（cacheRequest，请求拦截优先级：104）
        5. 重定向拦截器（redirect，请求拦截优先级：105，响应：302）
        6. 请求篡改拦截器（requestReplace，请求拦截优先级：111）
        7. 代理拦截器（proxy，请求拦截优先级：121）
        8. SNI拦截器（sni，请求拦截优先级：122）
    2. 响应拦截器：
        1. OPTIONS响应拦截器（options，响应拦截优先级：201）
        2. 缓存响应拦截器（cacheResponse，响应拦截优先级：202）
        3. 响应篡改拦截器（responseReplace，响应拦截优先级：203）
        4. 脚本拦截器（script，响应拦截优先级：211）

4. 域名白名单：

5. IP预设置：

6. DNS设置：

7. IP测速：


## 2、代理服务使用说明：


# 二、问题处理：

1. Linux安装证书失败的避坑
2. 解决Linux（deb）系统下无法安装根证书的问题
3. 在Arch/Fedora下的证书安装
4. Mac安装：`无法打开“dev-sidecar”，因为无法验证开发者。` 的解决方案
5. 在 WSL 中的使用方法

# 三、版本更新日志

https://github.com/docmirror/dev-sidecar/releases
