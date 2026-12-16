# unite-quiz
ポケモンユナイトに登場するポケモンの名前を当てるクイズです！

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>UNITEライセンス全部言えるかな？</title>
<style>
:root {
  --bg:#f3f5f8;
  --card:#fff;
  --ink:#202735;
  --accent:#e94545;
  --blue:#2878d0;
}
* { box-sizing:border-box; }
body {
  margin:0;
  padding:16px;
  background:var(--bg);
  color:var(--ink);
  font-family:-apple-system,BlinkMacSystemFont,"Helvetica Neue",sans-serif;
}
main { max-width:850px; margin:auto; }
h1 { text-align:center; font-size:25px; margin:12px 0 6px; }
.subtitle { text-align:center; color:#667085; font-size:13px; }
.panel {
  background:var(--card);
  border-radius:16px;
  padding:16px;
  margin:14px 0;
  box-shadow:0 3px 12px #0000000c;
}
.stats {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:8px;
  text-align:center;
}
.stat {
  background:#f1f5fa;
  border-radius:12px;
  padding:10px 4px;
}
.stat strong { display:block; font-size:23px; }
.stat span { color:#667085; font-size:12px; }
input {
  width:100%;
  padding:14px;
  font-size:17px;
  border:2px solid #d8dee8;
  border-radius:12px;
  outline:none;
}
input:focus { border-color:var(--blue); }
button {
  border:0;
  border-radius:12px;
  padding:13px 16px;
  font-size:15px;
  font-weight:bold;
  cursor:pointer;
}
button:disabled { opacity:.45; }
.primary { background:var(--accent); color:white; }
.secondary { background:#e9eef5; color:#263449; }
.buttons { display:flex; gap:8px; margin-top:10px; }
.buttons button { flex:1; }
.message { min-height:24px; margin-top:8px; font-weight:bold; }
.grid {
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(75px,1fr));
  gap:8px;
}
.cell {
  min-width:0;
  min-height:91px;
  background:#f5f7fa;
  border:1px solid #e2e7ef;
  border-radius:11px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  padding:5px 2px;
  text-align:center;
}
.cell img {
  width:64px;
  height:64px;
  object-fit:contain;
  image-rendering:pixelated;
}
.ball {
  width:43px;
  height:43px;
  border:3px solid #333;
  border-radius:50%;
  background:linear-gradient(to bottom,#ed4141 0 47%,#333 47% 54%,#fff 54% 100%);
  position:relative;
  margin:10px;
}
.ball:after {
  content:"";
  position:absolute;
  width:13px;
  height:13px;
  background:white;
  border:3px solid #333;
  border-radius:50%;
  top:12px;
  left:12px;
}
.name { font-size:11px; font-weight:bold; }
.hidden-name { color:#9aa4b2; font-size:11px; }
.cell.correct { background:#e9f8ee; border-color:#a5dfb8; }
#modal {
  display:none;
  position:fixed;
  inset:0;
  background:#0009;
  z-index:10;
  align-items:center;
  justify-content:center;
  padding:20px;
}
.modal-box {
  background:white;
  border-radius:18px;
  padding:24px;
  max-width:360px;
  width:100%;
  text-align:center;
}
.modal-box h2 { margin-top:0; }
footer {
  color:#77808d;
  font-size:11px;
  line-height:1.7;
  margin:24px 4px;
}
@media(max-width:420px) {
  body { padding:10px; }
  h1 { font-size:21px; }
  .grid { grid-template-columns:repeat(5,minmax(0,1fr)); gap:5px; }
  .cell { min-height:78px; }
  .cell img { width:54px; height:54px; }
}
</style>
</head>
<body>
<main>
  <h1>UNITEライセンス全部言えるかな？</h1>
  <div class="subtitle">制限時間10分！何匹答えられる？</div>

  <section class="panel">
    <div class="stats">
      <div class="stat"><strong id="count">0 / 102</strong><span>正解数</span></div>
      <div class="stat"><strong id="timer">10:00</strong><span>残り時間</span></div>
      <div class="stat"><strong id="percent">0%</strong><span>達成率</span></div>
    </div>
  </section>

  <section class="panel">
    <input id="answer" type="text" placeholder="ポケモンの名前を入力" autocomplete="off">
    <div class="buttons">
      <button class="primary" id="submit">回答する</button>
      <button class="secondary" id="start">スタート</button>
    </div>
    <div class="buttons">
      <button class="secondary" id="giveup">終了する</button>
      <button class="secondary" id="share">結果を共有</button>
    </div>
    <div class="message" id="message"></div>
  </section>

  <section class="panel">
    <div class="grid" id="grid"></div>
  </section>

  <footer>
    本ゲームは、ポケットモンスターおよびPokémon UNITEを題材とした非公式のファン制作コンテンツです。任天堂株式会社、株式会社クリーチャーズ、株式会社ゲームフリーク、株式会社ポケモンその他関係各社とは一切関係ありません。ポケットモンスター、ポケモン、Pokémonおよび関連する名称・キャラクター等は、各権利者に帰属します。
    <br><br>
    本ゲームは非営利・無料で公開しています。
  </footer>
</main>

<div id="modal">
  <div class="modal-box">
    <h2>チャレンジ終了！</h2>
    <p id="result"></p>
    <button class="primary" onclick="closeModal()">閉じる</button>
  </div>
</div>

<script>
const DATA = [
["ピカチュウ",25],["リザードン",6],["カビゴン",143],["イワパレス",558],
["ゲッコウガ",658],["ルカリオ",448],["フシギバナ",3],["ファイアロー",663],
["ワタシラガ",830],["バリヤード",122],["ゼラオラ",807],["エースバーン",815],
["ゲンガー",94],["アローラキュウコン",38],["カイリキー",68],["ウッウ",845],
["プクリン",40],["ヤドラン",80],["アブソル",359],["ガブリアス",445],
["サーナイト",282],["ハピナス",242],["カメックス",9],["マンムー",473],
["ニンフィア",700],["ヨクバリス",820],["ジュナイパー",724],["アマージョ",763],
["カイリュー",149],["オーロット",709],["ギルガルド",681],["フーパ",720],
["ジュラルドン",884],["マリルリ",184],["エーフィ",196],["マフォクシー",655],
["グレイシア",471],["マッシブーン",794],["バンギラス",248],["ミュウ",151],
["ドードリオ",84],["ハッサム",212],["ピクシー",36],["ゾロアーク",571],
["ヤミラミ",302],["ウーラオス",892],["ドラパルト",887],["キュワワー",764],
["ザシアン",888],["ヌメルゴン",706],["ラプラス",131],["シャンデラ",609],
["ブラッキー",197],["リーフィア",470],["インテレオン",818],["ミュウツーX",150],
["ミュウツーY",150],["バシャーモ",257],["ミミッキュ",778],["マスカーニャ",908],
["メタグロス",376],["ギャラドス",130],["ミライドン",1008],["タイレーツ",870],
["ソウブレイズ",937],["ホウオウ",250],["グレンアルマ",936],["ダークライ",491],
["コダック",54],["デカヌチャン",959],["ガラルギャロップ",78],["スイクン",245],
["アローラライチュウ",26],["マホイップ",869],["ラティオス",381],["ラティアス",380],
["パーモット",923],["エンペルト",395],["メガルカリオ",448],["メガリザードンX",6],
["ダダリン",781],["シャワーズ",134],["メガギャラドス",130],["メガリザードンY",6],
["ニャース",52],["ネギガナイト",865],["サンダー",145],["ファイヤー",146],
["フリーザー",144],["バクフーン",157],["オーダイル",160],["メガニウム",154],
["ラウドボーン",911],["ウェーニバル",914],["イベルタル",717],["パルキア",484],
["レシラム",643],["ソルガレオ",791],["モルペコ",877],["ストリンダー",849],
["サンダース",135],["ブースター",136]
];

const TOTAL = DATA.length;
const answered = new Set();
let started = false;
let ended = false;
let remaining = 600;
let interval = null;

const grid = document.getElementById("grid");
const input = document.getElementById("answer");
const message = document.getElementById("message");

function normalize(value) {
  return value
    .normalize("NFKC")
    .replace(/[‐‑‒–—―ー]/g,"")
    .replace(/\s/g,"")
    .toLowerCase();
}


const aliases = {
  "アローラキュウコン": ["キュウコン"],
  "アローラライチュウ": ["ライチュウ"],
  "ガラルギャロップ": ["ギャロップ"],
  "ミュウツーX": ["ミュウツーエックス"],
  "ミュウツーY": ["ミュウツーワイ"],
  "メガルカリオ": ["ルカリオ"],
  "メガリザードンX": ["リザードン", "メガリザードンエックス"],
  "メガリザードンY": ["リザードン", "メガリザードンワイ"],
  "メガギャラドス": ["ギャラドス"]
};


function spriteURL(id) {
  if (id <= 649) {
    return "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/" + id + ".png";
  }
  return "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/" + id + ".png";
}

function buildGrid() {
  grid.innerHTML = "";
  DATA.forEach((pokemon,index) => {
    const cell = document.createElement("div");
    cell.className = "cell";
    cell.id = "cell-" + index;
    cell.innerHTML = '<div class="ball"></div><div class="hidden-name">？？？</div>';
    grid.appendChild(cell);
  });
}

function updateStats() {
  const count = answered.size;
  document.getElementById("count").textContent = count + " / " + TOTAL;
  document.getElementById("percent").textContent =
    Math.round(count / TOTAL * 100) + "%";
}

function showPokemon(index) {
  const pokemon = DATA[index];
  const cell = document.getElementById("cell-" + index);
  cell.classList.add("correct");

  const img = document.createElement("img");
  img.src = spriteURL(pokemon[1]);
  img.alt = pokemon[0];
  img.onerror = function() {
    this.style.display = "none";
  };

  cell.innerHTML = "";
  cell.appendChild(img);

  const name = document.createElement("div");
  name.className = "name";
  name.textContent = pokemon[0];
  cell.appendChild(name);
}

function submitAnswer() {
  if (!started || ended) {
    message.textContent = "先にスタートを押してね！";
    return;
  }

  const value = normalize(input.value);
  if (!value) return;

  let found = -1;

  DATA.forEach((pokemon,index) => {
    const target = normalize(pokemon[0]);
    const extra = aliases[pokemon[0]] || [];
    const accepted = [target,...extra.map(normalize)];
    if (accepted.includes(value) && !answered.has(index)) {
      found = index;
    }
  });

  if (found >= 0) {
    answered.add(found);
    showPokemon(found);
    updateStats();
    message.textContent = "正解！ " + DATA[found][0];
    input.value = "";

    if (answered.size === TOTAL) finish();
  } else {
    const already = DATA.some((pokemon,index) =>
      normalize(pokemon[0]) === value && answered.has(index)
    );
    message.textContent = already ? "そのポケモンは回答済み！" : "見つからないよ！";
    input.select();
  }
}

function startGame() {
  if (started && !ended) return;

  clearInterval(interval);
  answered.clear();
  remaining = 600;
  started = true;
  ended = false;
  input.disabled = false;
  document.getElementById("start").disabled = true;
  document.getElementById("giveup").disabled = false;
  message.textContent = "スタート！どんどん入力してね！";

  buildGrid();
  updateStats();
  updateTimer();
  input.focus();

  interval = setInterval(() => {
    remaining--;
    updateTimer();
    if (remaining <= 0) finish();
  },1000);
}

function updateTimer() {
  const min = Math.floor(remaining / 60);
  const sec = remaining % 60;
  document.getElementById("timer").textContent =
    String(min).padStart(2,"0") + ":" + String(sec).padStart(2,"0");
}

function finish() {
  if (ended) return;
  ended = true;
  started = false;
  clearInterval(interval);
  input.disabled = true;
  document.getElementById("start").disabled = false;
  document.getElementById("giveup").disabled = true;

  const count = answered.size;
  document.getElementById("result").textContent =
    count + " / " + TOTAL + "匹正解！達成率 " +
    Math.round(count / TOTAL * 100) + "%";

  document.getElementById("modal").style.display = "flex";
}

function closeModal() {
  document.getElementById("modal").style.display = "none";
}

function shareResult() {
  const count = answered.size;
  const text = "UNITEライセンス全部言えるかな？\n" +
    count + " / " + TOTAL + "匹正解！\n" +
    "あなたは何匹言える？";

  if (navigator.share) {
    navigator.share({text:text}).catch(()=>{});
  } else if (navigator.clipboard) {
    navigator.clipboard.writeText(text)
      .then(()=>alert("結果をコピーしたよ！"))
      .catch(()=>alert(text));
  } else {
    alert(text);
  }
}

document.getElementById("submit").addEventListener("click",submitAnswer);
document.getElementById("start").addEventListener("click",startGame);
document.getElementById("giveup").addEventListener("click",finish);
document.getElementById("share").addEventListener("click",shareResult);

input.addEventListener("keydown",event=>{
  if (event.key === "Enter") submitAnswer();
});

buildGrid();
updateStats();
document.getElementById("giveup").disabled = true;
</script>
</body>
</html>
