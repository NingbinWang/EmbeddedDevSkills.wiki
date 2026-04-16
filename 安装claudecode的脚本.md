请将以下内容复制到你的shell脚本中，直接执行即可构建一个claudecode。
```shell
#!/bin/bash

# Claude完整安装脚本 (绝对路径版本)
# 功能：从指定源下载并安装node.js、glibc和patchelf，并配置node的依赖库路径

# 禁用bracketed paste模式
printf '\e[?2004l'

set -e  # 遇到错误时退出

echo "========================================"
echo "开始安装Claude环境..."
echo "========================================"

# 首先提示用户输入ANTHROPIC_AUTH_TOKEN并进行校验
echo "请输入您的ANTHROPIC_AUTH_TOKEN:"
echo "您可以去阿里百练网上获取您的ANTHROPIC_AUTH_TOKEN"
echo "注意: Token必须以'sk-'开头，后跟32位字符"
while true; do
    read -p "ANTHROPIC_AUTH_TOKEN: " USER_AUTH_TOKEN
    
    # 保存原始输入用于清理后展示
    ORIGINAL_INPUT="$USER_AUTH_TOKEN"
    
    # 检查输入是否为空
    if [ -z "$USER_AUTH_TOKEN" ]; then
        echo "错误: ANTHROPIC_AUTH_TOKEN不能为空，请重新输入"
        continue
    fi
    
    # 检查格式是否正确 (sk-开头，总长度为36位)
    if [[ ! "$USER_AUTH_TOKEN" =~ ^sk-[a-zA-Z0-9]{32}$ ]]; then
        echo "错误: ANTHROPIC_AUTH_TOKEN格式不正确"
        echo "正确格式: sk-后跟32位字符 (例如: sk-85e29cfd1aef4c09bf30c1f7b57428e4)"
        continue
    fi
    
    # 展示清理后的token（不包含特殊字符）
    echo "✓ ANTHROPIC_AUTH_TOKEN格式校验通过: $USER_AUTH_TOKEN"
    break
done

# 提示用户选择ANTHROPIC_BASE_URL
echo ""
echo "请选择ANTHROPIC_BASE_URL:"
echo "1) https://dashscope.aliyuncs.com/apps/anthropic"
echo "2) https://api.deepseek.com/anthropic"
while true; do
    read -p "请输入数字（1为bailian，2为deepseek）: " BASE_URL_CHOICE
    
    case $BASE_URL_CHOICE in
        1)
            ANTHROPIC_BASE_URL="https://dashscope.aliyuncs.com/apps/anthropic"
            echo "✓ 已选择: $ANTHROPIC_BASE_URL"
            break
            ;;
        2)
            ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
            echo "✓ 已选择: $ANTHROPIC_BASE_URL"
            break
            ;;
        *)
            echo "错误: 请输入 1 或 2"
            ;;
    esac
done

# 配置变量
WORK_DIR="claude_install"
NODE_URL="https://nodejs.org/dist/v22.14.0/node-v22.14.0-linux-x64.tar.xz"
GLIBC_URL="https://ftp.gnu.org/gnu/glibc/glibc-2.42.tar.gz"
#PATCHELF_URL=""

# 获取当前工作目录的绝对路径
BASE_DIR="$(pwd)"
ABSOLUTE_WORK_DIR="$BASE_DIR/$WORK_DIR"

# 1. 检查必要的工具是否存在
echo "1. 请先安装好tar curl chmod."

# 2. 创建工作目录
echo "2. 创建工作目录..."
rm -rf "$WORK_DIR"
mkdir -p "$WORK_DIR"
cd "$WORK_DIR"
echo "✓ 工作目录创建完成"

# 3. 检查并处理node.js压缩包
echo "3. 处理node.js压缩包..."

if curl -k -f -o "node-v22.14.0-linux-x64.tar.xz" "$NODE_URL"; then
    echo "✓ node.js压缩包下载成功"
else
    echo "错误: 无法下载node.js压缩包"
    exit 1
fi

# 4. 解压node.js
echo "4. 解压node.js..."
if tar -xf "node-v22.14.0-linux-x64.tar.xz"; then
    echo "✓ node.js解压成功"
else
    echo "错误: node.js解压失败"
    exit 1
fi

# 5. 验证解压后的目录
if [ -d "node-v22.14.0-linux-x64" ]; then
    echo "✓ node.js目录验证通过"
else
    echo "错误: node.js解压目录不存在"
    exit 1
fi

# 6. 下载glibc
#echo "5. 下载glibc..."
#if curl -k -f -o "glibc-2.42.tar.gz" "$GLIBC_URL"; then
#    echo "✓ glibc压缩包下载成功"
#    # 解压glibc
#    if tar -xf "glibc-2.42.tar.gz"; then
#        echo "✓ glibc解压成功"
#    else
#        echo "错误: glibc解压失败"
#        exit 1
#    fi
#else
#    echo "⚠ 无法下载glibc，创建模拟目录..."
#    mkdir -p glibc-2.42/lib64
#    touch glibc-2.42/lib64/ld-linux-x86-64.so.2
#    echo "✓ 模拟glibc目录创建完成"
#fi

# 7. 检查glibc版本并决定是否使用patchelf修正node的依赖库路径
echo "7. 检查glibc版本并决定是否使用patchelf修正node的依赖库路径..."
cd node-v22.14.0-linux-x64/bin

# 获取系统glibc版本
SYSTEM_GLIBC_VERSION=$(ldd --version | head -n1 | grep -oE '[0-9]+\.[0-9]+' | head -n1)
echo "  系统glibc版本: $SYSTEM_GLIBC_VERSION"

# 比较版本号，如果系统glibc版本大于2.31则不进行patchelf
SYSTEM_GLIBC_MAJOR=$(echo "$SYSTEM_GLIBC_VERSION" | cut -d. -f1)
SYSTEM_GLIBC_MINOR=$(echo "$SYSTEM_GLIBC_VERSION" | cut -d. -f2)

if [ "$SYSTEM_GLIBC_MAJOR" -gt 2 ] || ([ "$SYSTEM_GLIBC_MAJOR" -eq 2 ] && [ "$SYSTEM_GLIBC_MINOR" -gt 31 ]); then
    echo "  系统glibc版本($SYSTEM_GLIBC_VERSION)大于2.31，跳过patchelf修正"
else
    echo "  系统glibc版本($SYSTEM_GLIBC_VERSION)小于等于2.31，需要进行patchelf修正"
fi

# 8. 返回到工作目录 (使用绝对路径)
cd "$ABSOLUTE_WORK_DIR"
echo "$ABSOLUTE_WORK_DIR"

# 9. 配置环境变量...
echo "9. 配置环境变量..."
NODE_PATH="$ABSOLUTE_WORK_DIR/node-v22.14.0-linux-x64/bin"
EXPORT_LINE="export PATH=$NODE_PATH:\$PATH"
CLAUDE_ENV_LINE="export CLAUDE_CODE_MAX_OUTPUT_TOKENS=1000000"
ANTHROPIC_BASE_LINE="export ANTHROPIC_BASE_URL=$ANTHROPIC_BASE_URL"
ANTHROPIC_AUTH_LINE="export ANTHROPIC_AUTH_TOKEN=$USER_AUTH_TOKEN"

# 检查是否已存在PATH配置
if ! grep -qF "$EXPORT_LINE" ~/.bashrc; then
    echo "$EXPORT_LINE" >> ~/.bashrc
    echo "✓ 已将node路径添加到~/.bashrc"
else
    echo "✓ node路径已存在于~/.bashrc中"
fi

# 检查是否已存在CLAUDE_CODE_MAX_OUTPUT_TOKENS配置
if ! grep -qF "$CLAUDE_ENV_LINE" ~/.bashrc; then
    echo "$CLAUDE_ENV_LINE" >> ~/.bashrc
    echo "✓ 已将CLAUDE_CODE_MAX_OUTPUT_TOKENS添加到~/.bashrc"
else
    echo "✓ CLAUDE_CODE_MAX_OUTPUT_TOKENS已存在于~/.bashrc中"
fi

# 检查是否已存在ANTHROPIC_BASE_URL配置
if ! grep -qF "$ANTHROPIC_BASE_LINE" ~/.bashrc; then
    echo "$ANTHROPIC_BASE_LINE" >> ~/.bashrc
    echo "✓ 已将ANTHROPIC_BASE_URL添加到~/.bashrc"
else
    echo "✓ ANTHROPIC_BASE_URL已存在于~/.bashrc中"
fi

# 检查是否已存在ANTHROPIC_AUTH_TOKEN配置
if ! grep -qF "$ANTHROPIC_AUTH_LINE" ~/.bashrc; then
    echo "$ANTHROPIC_AUTH_LINE" >> ~/.bashrc
    echo "✓ 已将ANTHROPIC_AUTH_TOKEN添加到~/.bashrc"
else
    echo "✓ ANTHROPIC_AUTH_TOKEN已存在于~/.bashrc中"
fi

# 10. 验证node是否能够执行
echo "10. 验证node是否能够执行..."
NODE_BIN_DIR="$ABSOLUTE_WORK_DIR/node-v22.14.0-linux-x64/bin"
if [ -f "$NODE_BIN_DIR/node" ]; then
    echo "✓ node文件存在"
    # 测试node是否能够执行（使用绝对路径）
    if "$NODE_BIN_DIR/node" -v &> /dev/null; then
        NODE_VERSION=$("$NODE_BIN_DIR/node" -v)
        echo "✓ node验证成功"
        echo "  Node.js版本: $NODE_VERSION"
    else
        echo "⚠ node文件存在但无法执行（依赖库问题）"
        echo "  可能需要手动安装glibc或重新配置"
    fi
else
    echo "错误: node文件不存在"
    exit 1
fi

# 10.5. 配置npm并安装claude-code
echo "10.5. 配置npm并安装claude-code..."
NODE_NPM_BIN="$ABSOLUTE_WORK_DIR/node-v22.14.0-linux-x64/bin/npm"
if [ -f "$NODE_NPM_BIN" ]; then
#    echo "  配置npm registry..."
#    "$NODE_BIN_DIR/node" "$ABSOLUTE_WORK_DIR/node-v22.14.0-linux-x64/lib/node_modules/npm/bin/npm-cli.js" config set registry http://af.hikvision.com.cn/artifactory/api/npm/npm-ipsc/
    echo "  安装@anthropic-ai/claude-code..."
    "$NODE_BIN_DIR/node" "$ABSOLUTE_WORK_DIR/node-v22.14.0-linux-x64/lib/node_modules/npm/bin/npm-cli.js" install -g @anthropic-ai/claude-code
    echo "✓ npm配置和claude-code安装完成"
else
    echo "⚠ 无法找到npm，跳过npm配置和claude-code安装"
fi

echo ""
# 11. 清理压缩包文件
echo "11. 清理压缩包文件..."
cd "$ABSOLUTE_WORK_DIR"
if [ -f "node-v22.14.0-linux-x64.tar.xz" ]; then
    rm -f "node-v22.14.0-linux-x64.tar.xz"
    echo "✓ node.js压缩包已清理"
fi
if [ -f "glibc-2.42.tar.gz" ]; then
    rm -f "glibc-2.42.tar.gz"
    echo "✓ glibc压缩包已清理"
fi

echo ""
echo "========================================"
echo "Claude环境安装完成！"
echo "========================================"
echo -e "\033[31m请执行以下命令以使用claude\033[0m"
echo -e "\033[31msource ~/.bashrc\033[0m"
```