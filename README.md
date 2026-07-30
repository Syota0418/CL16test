<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>山の朝を歩こう</title>
</head>

<body>

  <h1>山の朝を歩こう</h1>

  <h2>山の朝が気持ちいい理由</h2>

  <p>
    朝はやい時間の山道には、日中とはちがう良さがあります。
  </p>

  <ul>
    <li>空気がすんでいて、遠くまで見わたせる</li>
    <li>鳥の声がよく聞こえる</li>
    <li>日ざしがやわらかく、歩きやすい</li>
  </ul>

  <svg width="500" height="300" viewBox="0 0 500 300"
       xmlns="http://www.w3.org/2000/svg">

    <!-- 背景 -->
    <rect width="500" height="300" fill="#f6d487" />

    <!-- 奥の山 -->
    <polygon points="0,220 110,120 220,220"
             fill="#7bc49b" />

    <polygon points="250,220 390,110 500,220"
             fill="#7bc49b" />

    <!-- 太陽 -->
    <circle cx="250" cy="190" r="50"
            fill="#f4a825" />

    <!-- 手前の山 -->
    <polygon points="0,240 130,150 260,240"
             fill="#2e9e5b" />

    <polygon points="180,240 350,140 500,240"
             fill="#2e9e5b" />

    <!-- 地面 -->
    <rect x="0" y="230" width="500" height="70"
          fill="#168f46" />

    <!-- 左の木 -->
    <rect x="75" y="220" width="12" height="35"
          fill="#795548" />

    <circle cx="81" cy="210" r="20"
            fill="#267a42" />

    <!-- 右の木 -->
    <rect x="410" y="220" width="12" height="35"
          fill="#795548" />

    <circle cx="416" cy="210" r="20"
            fill="#267a42" />

    <!-- 鳥 -->
    <path d="M145 80 Q155 68 165 80 Q175 68 185 80"
          fill="none" stroke="#444" stroke-width="3" />

    <path d="M330 65 Q340 53 350 65 Q360 53 370 65"
          fill="none" stroke="#444" stroke-width="3" />

  </svg>

  <h2>HTML メモ（記号の書き方）</h2>

  <p>&lt;h2&gt; は中見出しをあらわすタグです。</p>

  <p>画像を表示するには &lt;img&gt; タグを使います。</p>

  <p>&amp;yen; と書くと、円記号 &yen; になります。</p>

  <p>&amp;copy; と書くと、著作権マーク &copy; になります。</p>

</body>
</html>
