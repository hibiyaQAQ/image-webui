# Ubuntu systemd 部署说明

这个项目是 Next.js 应用，生产环境建议使用以下流程：

```bash
cd /opt/image-edit-webui
npm install
npm run build
```

## 1. 准备环境变量文件

```bash
sudo mkdir -p /etc/image-edit-webui
sudo cp /opt/image-edit-webui/deploy/systemd/image-edit-webui.env.example /etc/image-edit-webui/image-edit-webui.env
sudo nano /etc/image-edit-webui/image-edit-webui.env
```

至少建议填入：

```env
OPENAI_API_KEY=sk-xxxx
OPENAI_BASE_URL=https://api.openai.com/v1
```

## 2. 安装 systemd 服务

先按实际机器情况修改这两个字段：

- `deploy/systemd/image-edit-webui.service` 里的 `User` / `Group`
- `deploy/systemd/image-edit-webui.service` 里的 `WorkingDirectory`

然后执行：

```bash
sudo cp /opt/image-edit-webui/deploy/systemd/image-edit-webui.service /etc/systemd/system/image-edit-webui.service
sudo systemctl daemon-reload
sudo systemctl enable --now image-edit-webui
```

## 3. 查看运行状态

```bash
sudo systemctl status image-edit-webui
sudo journalctl -u image-edit-webui -f
```

## 4. 更新代码后的重启方式

```bash
cd /opt/image-edit-webui
git pull
npm install
npm run build
sudo systemctl restart image-edit-webui
```

## 说明

- 服务固定监听 `7008` 端口。
- 服务会监听 `0.0.0.0`，因此可被局域网或反向代理访问。
- 图片历史数据默认写入 `/var/lib/image-edit-webui`，不会和代码目录混在一起。
- 如果你的 Node.js 是通过 `nvm` 安装的，需要把服务文件中的 `PATH` 或 `ExecStart` 改成实际 Node 路径。
