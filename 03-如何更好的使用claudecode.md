## vscode插件Claude Code for VS Code的使用
在Claude Code for VS Code中，直接添加环境变量，让你哪怕没有安装claude也能够正常使用，只要有插件即可
```json
        {
            "name": "ANTHROPIC_BASE_URL",
            "value": "http://xxxxxxxxxx/anthropic/model"
        },
        {
            "name": "ANTHROPIC_AUTH_TOKEN",
            "value": "sk-xxxxxxxxxxxxxx"
        },
        {
            "name": "ANTHROPIC_DEFAULT_HAIKU_MODEL",
            "value": "Qwen3-Coder-Flash",
        },
        {
            "name": "CLAUDE_CODE_MAX_OUTPUT_TOKENS",
            "value": "1000000"
        }
```
注意请替换自己的ANTHROPIC_BASE_URL与ANTHROPIC_AUTH_TOKEN，一般需要自己去官网申请

# 使用过程中遇到的问题
总结遇到过的claude code问题

## token越界

* /clear -清空上下文