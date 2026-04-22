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

例如
```
API Error: 400 {"error":{"message":"This model's maximum context length is 102400 tokens. However, you requested 128700 tokens (63164 in the messages, 65536 in the completion). Please reduce the length of the messages or completion.","type":"invalid_request_error","param":null,"code":"invalid_request_error"}}
```
可以使用以下命令
* /clear - 清空上下文
* /context  - 查看上下文有哪些，是什么原因导致的