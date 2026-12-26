# 健康证查验（静态站）

- `index.html`：查验页，URL 形如 `index.html?no=JKZ1101052025001234`
- `verify_db.json`：证件数据表，证号 → 证件信息

部署：把本目录推到 GitHub Pages 仓库根目录即可。
新增证件：编辑 verify_db.json 加一条，或本地用 `健康证工具.html` 的「登记到查验服务」后重新上传。
