# GitHub Pages 详细部署指南

## 准备工作
- 一个邮箱地址（用于注册GitHub账号）
- 您的黑暗三人格测试项目文件（index.html）

## 详细步骤

### 1. 注册GitHub账号
1. 打开 [GitHub官网](https://github.com)
2. 点击右上角的"Sign up"按钮
3. 填写注册信息：
   - 用户名（将用于您的网址）
   - 邮箱地址
   - 密码
4. 完成验证步骤
5. 验证邮箱地址

### 2. 创建新仓库
1. 登录后，点击右上角的"+"图标，选择"New repository"
2. 在创建页面填写：
   - Repository name: `dark-triad-test`（或其他您喜欢的名称）
   - Description: `黑暗三人格心理测试`（可选）
   - 选择"Public"（必须是公开仓库）
   - 勾选"Add a README file"（可选）
3. 点击"Create repository"按钮

### 3. 上传项目文件
方法一：通过网页上传（推荐新手）
1. 在仓库页面，点击"Add file"按钮，选择"Upload files"
2. 拖拽您的`index.html`文件到上传区域，或点击"choose your files"选择文件
3. 滚动到页面底部，在"Commit changes"区域填写：
   - 标题：`Initial commit`
   - 描述：`Add dark triad test files`
4. 点击"Commit changes"按钮

方法二：通过Git命令行（适合有经验用户）
```bash
# 克隆仓库到本地
git clone https://github.com/您的用户名/dark-triad-test.git

# 进入项目目录
cd dark-triad-test

# 复制您的index.html文件到这个目录

# 提交并推送更改
git add .
git commit -m "Add dark triad test files"
git push origin main
```

### 4. 启用GitHub Pages
1. 在仓库页面，点击顶部的"Settings"选项卡
2. 在左侧导航栏中，向下滚动找到并点击"Pages"
3. 在"Build and deployment"部分：
   - Source: 选择"Deploy from a branch"
   - Branch: 选择"main"（或"master"，取决于您的默认分支名称）
   - Folder: 选择"/ (root)"
4. 点击"Save"按钮
5. 等待几分钟，页面会显示您的网站已部署

### 5. 获取公开链接
部署成功后，您会在GitHub Pages设置页面看到类似这样的信息：
"Your site is live at https://[您的用户名].github.io/dark-triad-test/"

这个链接就是您的公开测试链接，可以直接分享给任何人。

## 6. 验证部署
1. 点击生成的链接，确保测试页面正常加载
2. 测试所有功能是否正常工作
3. 确认背景音乐可以正常播放和暂停

## 7. 后续维护
- 如果需要更新测试内容，只需修改index.html文件并重新上传
- 每次提交后，GitHub Pages会自动重新部署您的网站
- 更改通常在几分钟内生效

## 注意事项
- GitHub Pages仅支持静态网站，这正是我们的测试项目所适合的
- 确保您的仓库是公开的（Public），私有仓库需要付费才能使用GitHub Pages
- 国内访问GitHub Pages速度通常良好，但如果遇到问题，可以考虑使用国内镜像或其他部署方案

## 常见问题解决
- **部署后页面空白？** 检查文件是否上传到正确位置，确保index.html在根目录
- **链接404错误？** 等待几分钟再试，部署可能需要时间
- **音乐无法播放？** 检查音频链接是否正确，确保使用HTTPS协议
