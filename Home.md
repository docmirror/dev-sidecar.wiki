> 注：文档Wiki还在完善中，敬请期待更多内容。

# 一、功能说明：

## 1、加速服务使用说明：

1. 启动代理服务
2. 拦截设置：
    1. 请求拦截器：
        1. OPTIONS拦截器（options，拦截优先级：1）
        2. 快速成功拦截器（success，拦截优先级：101）
        3. 重定向拦截器（redirect，拦截优先级：102）
        4. 快速失败拦截器（abort，拦截优先级：103）
        5. 缓存请求拦截器（cacheRequest，拦截优先级：104）
        6. 请求篡改拦截器（requestReplace，拦截优先级：111）
        7. 代理拦截器（proxy，拦截优先级：121）
        8. SNI拦截器（sni，拦截优先级：122）
    2. 响应拦截器：
        1. 
    3. 请求响应拦截器：
        1. 缓存拦截器（cache，请求拦截优先级：104）

## 2、根证书使用说明：

1. [为什么需要安装根证书这么高风险性的步骤](https://github.com/docmirror/dev-sidecar/blob/master/doc/caroot.md)


# 二、问题处理：

1. Linux安装证书失败的避坑
2. 解决Linux（deb）系统下无法安装根证书的问题
3. 在Arch/Fedora下的证书安装
4. Mac安装：`无法打开“dev-sidecar”，因为无法验证开发者。` 的解决方案
5. 在 WSL 中的使用方法