修改 ~/.vscode/extensions/vscodevim.vim-xxx/package.json文件

将vim.useCtrlKeys配置项中的 default 修改为 false 即可

```
"vim.useCtrlKeys": {
    "type": "boolean",
    "description": "Enable some vim ctrl key commands that override otherwise common operations, like ctrl+c",
    "default": false
}
```