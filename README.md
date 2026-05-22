# Ai-
Ai
<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>AthZz AI - Script Studio Lite</title>
<style>
body{
  margin:0;
  font-family:Arial, sans-serif;
  background:#0f172a;
  color:white;
}
header{
  padding:15px;
  text-align:center;
  background:#111827;
  font-size:18px;
  font-weight:bold;
}
.container{
  display:flex;
  flex-direction:column;
  height:calc(100vh - 60px);
}
.chat{
  flex:1;
  overflow-y:auto;
  padding:10px;
}
.msg{
  margin:8px 0;
  padding:10px;
  border-radius:10px;
  max-width:80%;
  white-space:pre-wrap;
}
.user{
  background:#2563eb;
  margin-left:auto;
}
.ai{
  background:#1f2937;
  margin-right:auto;
}
.inputBox{
  display:flex;
  padding:10px;
  background:#111827;
}
input{
  flex:1;
  padding:10px;
  border:none;
  border-radius:8px;
  outline:none;
}
button{
  margin-left:10px;
  padding:10px 15px;
  border:none;
  border-radius:8px;
  background:#22c55e;
  color:black;
  font-weight:bold;
  cursor:pointer;
}
pre{
  background:#0b1020;
  padding:10px;
  border-radius:8px;
  overflow-x:auto;
}
</style>
</head>
<body><header>AthZz AI - Script Studio Lite</header><div class="container">
  <div id="chat" class="chat"></div>  <div class="inputBox">
    <input id="input" placeholder="Tulis request script Roblox Studio Lite..." />
    <button onclick="sendMsg()">Kirim</button>
  </div>
</div><script>
function addMsg(text, type){
  const div = document.createElement('div');
  div.className = 'msg ' + type;
  div.innerHTML = text;
  document.getElementById('chat').appendChild(div);
  document.getElementById('chat').scrollTop = 999999;
}

function generateScript(prompt){
  prompt = prompt.toLowerCase();

  if(prompt.includes('kill') || prompt.includes('damage')){
    return `-- Script Damage NPC\nlocal npc = script.Parent\nwhile true do\n wait(1)\n npc.Humanoid.Health -= 10\nend`;
  }

  if(prompt.includes('gui')){
    return `-- GUI Button\nlocal gui = Instance.new('ScreenGui', game.Players.LocalPlayer.PlayerGui)\nlocal btn = Instance.new('TextButton', gui)\nbtn.Text = "Click Me"\nbtn.Size = UDim2.new(0,200,0,50)`;
  }

  if(prompt.includes('petir') || prompt.includes('lightning')){
    return `-- Lightning Effect\nlocal light = Instance.new('PointLight')\nlight.Brightness = 10\nlight.Range = 20\nlight.Parent = workspace`;
  }

  return "-- Script belum tersedia, coba request lain";
}

function sendMsg(){
  const input = document.getElementById('input');
  const text = input.value;
  if(!text) return;

  addMsg(text, 'user');
  const reply = generateScript(text);
  addMsg('<pre>' + reply + '</pre>', 'ai');input.value = ''; } </script>

</body>
</html>
