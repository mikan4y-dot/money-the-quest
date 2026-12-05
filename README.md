# money-the-quest
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>マネー＆ラン クエスト！未来の億万長者育成</title>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --bg: #0f172a;
            --card: #1e293b;
            --primary: #38bdf8;
            --gold: #fbbf24;
            --run: #f97316;
            --success: #10b981;
            --text: #f8fafc;
            --text-muted: #94a3b8;
        }
        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            font-family: 'M PLUS Rounded 1c', sans-serif;
            background-color: var(--bg);
            color: var(--text);
            max-width: 500px;
            margin: 0 auto;
            padding: 14px;
            padding-bottom: 60px;
        }
        /* ステータス画面 */
        .status-card {
            background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
            border: 2px solid #334155;
            border-radius: 20px;
            padding: 16px;
            margin-bottom: 14px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
            position: sticky;
            top: 8px;
            z-index: 100;
        }
        .status-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }
        .player-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .avatar {
            width: 48px;
            height: 48px;
            background: linear-gradient(135deg, #fbbf24, #f97316);
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.7rem;
            box-shadow: 0 4px 12px rgba(249, 115, 22, 0.35);
        }
        .level-box {
            display: flex;
            flex-direction: column;
        }
        .level-text {
            font-size: 1.3rem;
            font-weight: 800;
            color: var(--gold);
            line-height: 1.1;
        }
        .title-text {
            font-size: 0.78rem;
            color: var(--primary);
            font-weight: 700;
            margin-top: 2px;
        }
        .badges-col {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 4px;
        }
        .streak-badge {
            background: rgba(249, 115, 22, 0.15);
            border: 1px solid var(--run);
            color: #fdba74;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 800;
        }
        .dist-badge {
            background: rgba(56, 189, 248, 0.15);
            border: 1px solid var(--primary);
            color: #bae6fd;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 800;
        }
        .xp-bar-bg {
            width: 100%;
            height: 12px;
            background-color: #0f172a;
            border-radius: 999px;
            overflow: hidden;
            border: 1px solid #334155;
        }
        .xp-bar-fill {
            height: 100%;
            background: linear-gradient(90deg, #38bdf8, #fbbf24);
            width: 0%;
            transition: width 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .xp-text {
            text-align: right;
            font-size: 0.72rem;
            color: var(--text-muted);
            margin-top: 4px;
            font-weight: 700;
        }

        /* 4つのタブ切り替え */
        .tabs {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 6px;
            margin-bottom: 16px;
        }
        .tab-btn {
            padding: 10px 4px;
            background: var(--card);
            border: 2px solid #334155;
            color: var(--text-muted);
            border-radius: 12px;
            font-family: inherit;
            font-size: 0.78rem;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.2s;
            text-align: center;
        }
        .tab-btn.active {
            background: var(--primary);
            color: #0f172a;
            border-color: var(--primary);
        }

        /* セクション共通 */
        .tab-section {
            display: none;
        }
        .tab-section.active {
            display: block;
            animation: fadeIn 0.25s ease;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .section-desc {
            font-size: 0.78rem;
            color: var(--text-muted);
            margin: 0 0 10px 4px;
        }
        .cat-label {
            font-size: 0.85rem;
            font-weight: 800;
            color: var(--gold);
            margin: 16px 0 8px 4px;
        }
        .cat-label.run-label {
            color: #fb923c;
        }

        /* クエストカード */
        .quest-card {
            background: var(--card);
            border: 2px solid #334155;
            border-radius: 16px;
            padding: 14px;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            cursor: pointer;
            transition: all 0.15s;
            user-select: none;
        }
        .quest-card:active {
            transform: scale(0.97);
        }
        .quest-card.done {
            background: rgba(16, 185, 129, 0.12);
            border-color: var(--success);
        }
        .quest-card.run-card {
            border-color: rgba(249, 115, 22, 0.4);
        }
        .quest-card.run-card.done {
            background: rgba(249, 115, 22, 0.15);
            border-color: var(--run);
        }
        .quest-left {
            display: flex;
            align-items: flex-start;
            gap: 12px;
            flex: 1;
        }
        .check-circle {
            width: 26px;
            height: 26px;
            border-radius: 50%;
            border: 2px solid #64748b;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            margin-top: 2px;
            font-size: 14px;
            color: transparent;
            transition: all 0.2s;
        }
        .quest-card.done .check-circle {
            background: var(--success);
            border-color: var(--success);
            color: white;
        }
        .quest-card.run-card.done .check-circle {
            background: var(--run);
            border-color: var(--run);
        }
        .quest-title {
            font-size: 0.9rem;
            font-weight: 700;
            line-height: 1.4;
        }
        .quest-sub {
            font-size: 0.74rem;
            color: var(--text-muted);
            margin-top: 3px;
            line-height: 1.3;
        }
        .quest-card.done .quest-title {
            color: #a7f3d0;
            text-decoration: line-through;
        }
        .quest-card.run-card.done .quest-title {
            color: #fed7aa;
        }
        .xp-reward {
            background: rgba(251, 191, 36, 0.15);
            color: var(--gold);
            font-size: 0.75rem;
            font-weight: 800;
            padding: 5px 9px;
            border-radius: 8px;
            margin-left: 8px;
            white-space: nowrap;
        }
        .run-card .xp-reward {
            background: rgba(249, 115, 22, 0.2);
            color: #fdba74;
        }

        /* 走行距離＆メモ帳用のフォーム・カード */
        .box-card {
            background: var(--card);
            border: 2px solid #334155;
            border-radius: 16px;
            padding: 16px;
            margin-bottom: 14px;
        }
        .total-run-display {
            text-align: center;
            padding: 12px;
            background: rgba(249, 115, 22, 0.1);
            border: 1px solid rgba(249, 115, 22, 0.4);
            border-radius: 12px;
            margin-bottom: 14px;
        }
        .total-run-num {
            font-size: 2rem;
            font-weight: 800;
            color: #fb923c;
        }
        .goal-sub {
            font-size: 0.78rem;
            color: #fdba74;
            margin-top: 4px;
        }
        .input-row {
            display: flex;
            gap: 8px;
            margin-bottom: 10px;
        }
        input[type="number"], input[type="text"], textarea {
            width: 100%;
            background: #0f172a;
            border: 2px solid #334155;
            color: var(--text);
            padding: 12px;
            border-radius: 12px;
            font-family: inherit;
            font-size: 0.95rem;
            outline: none;
        }
        input:focus, textarea:focus {
            border-color: var(--primary);
        }
        .action-btn {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 12px;
            font-family: inherit;
            font-size: 0.95rem;
            font-weight: 800;
            cursor: pointer;
            transition: transform 0.1s;
        }
        .action-btn:active {
            transform: scale(0.98);
        }
        .btn-run {
            background: linear-gradient(135deg, #f97316, #ea580c);
            color: white;
        }
        .btn-idea {
            background: linear-gradient(135deg, #38bdf8, #0284c7);
            color: #0f172a;
        }
        .log-item {
            background: #0f172a;
            border: 1px solid #334155;
            border-radius: 12px;
            padding: 12px;
