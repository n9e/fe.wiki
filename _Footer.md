# 1.前端构建结果配置统一url前置项

在package.json里面的scripts里面有build：prefix的脚本，里面有设置VITE-PREFIX设置项，就是前端资源打包完成后的统一url前置项，这里假设说修改成`VITE_PREFIX=/nightingale`,
然后执行`npm run build:prefix`,就会生成打包结果在pub目录下，在index.html中检查到前端资源已经加上了前缀，这里是一个例子
`<link rel="stylesheet" href="/nightingale/assets/index-4f0b5f85.css">`


# 2.nginx配置

```
   server {
    listen       8765;
    server_name  _;

    # 全局跨域设置（可选）
    add_header Access-Control-Allow-Origin *;
    add_header 'Access-Control-Allow-Credentials' 'true';
    add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';

    # 夜莺前端配置（带 /nightingale 前缀）
    location ~ ^/nightingale/ {
        # 静态资源目录（需替换为你的实际路径）
        alias 构建后资源地址/;  # 末尾必须加 /，例如 /root/n9e/pub/
        index  index.html;
        # 处理前端路由（Vue/React 的 history 模式）
        try_files $uri $uri/ /nightingale/index.html;
    }

    # 后端 API 代理（指向远程服务器）
    location /api/ {
        proxy_pass http://服务器地址/;  # 末尾的 / 必须保留！
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}```

```

# 3.资源访问说明

## 3.1 访问地址

本地开发环境：http://localhost:8765/nightingale/
生产环境：http://[域名或IP]:8765/nightingale/

## 3.2 注意事项

访问路径必须带上末尾的 /
不带末尾 / 会导致 404 错误
确保 alias 路径正确指向构建后的资源目录