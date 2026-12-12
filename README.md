<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>匡云强 - 个人主页</title>
    <!-- 引入现代图标库 Remix Icon -->
    <link href="https://cdn.jsdelivr.net/npm/remixicon@3.5.0/fonts/remixicon.css" rel="stylesheet">
    <style>
        /* 基础重置与变量 */
        :root {
            --bg-color: #0D1117;
            --card-bg: #161B22;
            --border-color: #30363D;
            --text-main: #C9D1D9;
            --text-muted: #8B949E;
            --accent-blue: #58A6FF;
            --accent-yellow: #E3B341;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: #000; /* 最外层黑色，突出手机屏幕感 */
            display: flex;
            justify-content: center;
            color: var(--text-main);
            -webkit-font-smoothing: antialiased;
        }

        /* 模拟手机容器 */
        .app-container {
            width: 100%;
            max-width: 414px; /* iPhone 宽度 */
            background-color: var(--bg-color);
            height: 100vh;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow-y: auto;
        }

        /* 顶部导航 */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 20px;
            position: sticky;
            top: 0;
            background-color: rgba(13, 17, 23, 0.8);
            backdrop-filter: blur(10px);
            z-index: 10;
        }

        .header i {
            font-size: 24px;
            color: var(--accent-blue);
            cursor: pointer;
        }

        .header-actions {
            display: flex;
            gap: 16px;
        }

        /* 个人信息区域 */
        .profile-section {
            padding: 10px 20px 20px;
        }

        .profile-header {
            display: flex;
            align-items: center;
            gap: 16px;
            margin-bottom: 16px;
        }

        .avatar {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            border: 2px solid var(--border-color);
            object-fit: cover;
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        }

        .name-info h1 {
            font-size: 22px;
            font-weight: 600;
            color: #FFF;
            letter-spacing: 1px;
        }

        .name-info p {
            font-size: 15px;
            color: var(--text-muted);
            margin-top: 4px;
        }

        /* 设置状态按钮 */
        .status-btn {
            display: flex;
            align-items: center;
            background-color: #21262D;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 10px 14px;
            font-size: 14px;
            color: var(--text-main);
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .status-btn:hover {
            background-color: #30363D;
        }

        .status-btn i {
            margin-right: 8px;
            color: var(--text-muted);
        }

        .status-btn .edit-icon {
            margin-left: auto;
            margin-right: 0;
        }

        /* 个人兴趣 & 数据 */
        .meta-info {
            margin-top: 20px;
        }

        .meta-info h2 {
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 12px;
            color: #FFF;
        }

        .meta-row {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 14px;
            color: var(--text-muted);
            margin-bottom: 8px;
        }

        .meta-row i {
            font-size: 16px;
        }

        /* 热门项目区块 */
        .section-title {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 16px;
            font-weight: 600;
            padding: 20px 20px 12px;
            color: #FFF;
        }

        .repo-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            margin: 0 20px;
            padding: 16px;
            transition: transform 0.2s ease, border-color 0.2s ease;
            cursor: pointer;
        }

        .repo-card:hover {
            border-color: var(--text-muted);
            transform: translateY(-2px);
        }

        .repo-header {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 10px;
        }

        .repo-avatar {
            width: 20px;
            height: 20px;
            border-radius: 50%;
        }

        .repo-username {
            font-size: 13px;
            color: var(--text-muted);
        }

        .repo-name {
            font-size: 18px;
            font-weight: 600;
            color: var(--text-main);
            margin-bottom: 16px;
        }

        .repo-stars {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 14px;
            color: var(--text-muted);
        }

        .repo-stars i {
            color: var(--accent-yellow);
        }

        /* 列表菜单 */
        .list-menu {
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 4px;
            flex-grow: 1;
        }

        .list-item {
            display: flex;
            align-items: center;
            padding: 14px 12px;
            border-radius: 10px;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        .list-item:hover {
            background-color: #21262D;
        }

        .list-icon {
            width: 32px;
            height: 32px;
            border-radius: 8px;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-right: 16px;
            font-size: 18px;
            color: #FFF;
        }

        .icon-repo { background-color: #2F81F7; }
        .icon-org { background-color: #F0883E; }
        .icon-star { background-color: #E3B341; }

        .list-text {
            font-size: 16px;
            color: var(--text-main);
        }

        .list-count {
            margin-left: auto;
            font-size: 14px;
            color: var(--text-muted);
        }

        /* 底部导航栏 */
        .bottom-nav {
            position: sticky;
            bottom: 0;
            display: flex;
            justify-content: space-around;
            padding: 12px 0 24px;
            background-color: rgba(13, 17, 23, 0.95);
            backdrop-filter: blur(10px);
            border-top: 1px solid var(--border-color);
        }

        .nav-item {
            display: fle