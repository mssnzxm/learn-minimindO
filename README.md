# Learn MiniMind-O

MiniMind-O 学习教程静态网站。内容面向想从源码、训练数据、推理脚本和 WebUI 入手学习 MiniMind-O 的读者。

## 本地预览

```bash
python3 serve.py --port 8765
```

然后访问：

```text
http://127.0.0.1:8765/
```

也可以直接用任意静态服务器托管当前目录。

## Cloudflare Pages 部署

推荐设置：

- Framework preset: `None`
- Build command: 留空
- Build output directory: `.`
- Root directory: `/`

命令行部署也可以使用：

```bash
npx wrangler pages deploy . --project-name learn-minimindo
```

## 内容来源

教程内容基于本地 MiniMind-O 代码阅读和公开资料整理，主要参考：

- https://github.com/jingyaogong/minimind-o
- http://arxiv.org/abs/2605.03937
- https://huggingface.co/collections/jingyaogong/minimind-o
- https://modelscope.cn/studios/gongjy/MiniMind-O
