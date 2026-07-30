import random
import datetime

# 運勢のリスト
fortunes = [
    "🚀 大吉 - 今日は最高の一日になります！新しいことに挑戦しましょう。",
    "☀️ 吉 - 良い運気です。落ち着いて過ごせば幸運が訪れます。",
    "☁️ 中吉 - 平穏な一日。日頃の努力が報われるかもしれません。",
    "☂️ 小吉 - 少し注意が必要ですが、慎重に行動すれば大丈夫です。",
    "🌟 特別 - 何かが起こる予感！直感を信じて動いてみて。"
]

# ランダムなメッセージのリスト
messages = [
    "コードを書くのに最適な日です。",
    "美味しいものを食べると運気が上がります。",
    "深呼吸をして、リラックスしましょう。",
    "小さな幸せを見つけられる日です。",
    "GitHub Actionsが正常に動いています！"
]

def generate_report():
    # 今日の日付を取得
    today = datetime.date.today()
    
    # 運勢とメッセージをランダムに選択
    fortunes_today = random.choice(fortunes)
    message_today = random.choice(messages)
    
    # レポートを作成
    report = f"""
========================================
✨ 今日の運勢レポート ✨
----------------------------------------
📅 日付: {today}
🔮 運勢: {fortunes_today}
📝 メッセージ: {message_today}
========================================
    """
    return report

if __name__ == "__main__":
    result = generate_report()
    print(result)
