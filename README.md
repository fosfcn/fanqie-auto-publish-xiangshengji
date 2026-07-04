# 🍅 鲜生记番茄小说自动发布项目

基于 [hchcx/fanqie_auto_publish](https://github.com/hchcx/fanqie_auto_publish) 发布《鲜生记》（700章·约210万字）到番茄小说。

## 使用

```bash
pip install playwright pillow
playwright install chromium
python login.py     # 一次性扫码登录
python publish.py   # 全自动发布
```

## 目录

```
chapters/鲜生记/     # 700个章节txt文件，格式：NNN 第NNN章.txt
```

## 番茄平台限制

- 每日限更3-5章
- 需勾选"AI生成"声明
- Cookie会过期需重新登录
