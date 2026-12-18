
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Love Ibrahim</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;overflow:hidden;background:#000}
canvas{width:100%;height:100%;display:block}
h1{
 position:absolute;top:12%;width:100%;
 text-align:center;
 color:#f9c7d8;
 font:clamp(22px,5vw,32px) Georgia,serif;
 letter-spacing:4px;
 text-shadow:0 0 10px #ff477e,0 0 28px #b50045;
}
</style>
</head>
<body>
<h1>MY LOVE IBRAHIM</h1>
<canvas id="heart"></canvas>

<script>
const canvas=document.getElementById("heart");
const ctx=canvas.getContext("2d");

const words=[
 "أحبك","I LOVE YOU","TE AMO","JE T'AIME",
 "TI AMO","愛してる","사랑해","我爱你",
 "ICH LIEBE DICH","EU TE AMO","TE QUIERO",
 "SENI SEVIYORUM","VOLIM TE","KOCHAM CIĘ",
 "Я ТЕБЯ ЛЮБЛЮ","Σ'ΑΓΑΠΩ","Mahal kita",
 "Люблю тебя","Te iubesc","Szeretlek",
 "Ik hou van jou","ฉันรักคุณ","אני אוהב אותך"
];

let W,H,D,S,items=[];
let startTime=performance.now();

function inside(x,y){
 const a=x*x+y*y-1;
 return a*a*a-x*x*y*y*y<=0;
}

function resize(){
 W=innerWidth;
 H=innerHeight;
 D=Math.min(devicePixelRatio||1,2);
 canvas.width=W*D;
 canvas.height=H*D;
 ctx.setTransform(D,0,0,D,0,0);
 S=Math.min(W*.39,H*.29);
 buildHeart();
}

function buildHeart(){
 items=[];
 const font=Math.max(7,Math.min(10,S*.026));
 const rowGap=font*1.25;
 const spacing=font*.22;

 ctx.font=`bold ${font}px Georgia`;
 let index=0;

 for(let py=-S*1.02;py<=S*.92;py+=rowGap){
  const y=-py/S;
  const margin=font*.75/S;
  let left=null;
  let intervals=[];
  const step=.0012;

  for(let x=-1.3;x<=1.3;x+=step){
   const safe=inside(x,y+margin)&&inside(x,y-margin);
   if(safe&&left===null)left=x;
   if(!safe&&left!==null){
    intervals.push([left,x]);
    left=null;
   }
  }
  if(left!==null)intervals.push([left,1.3]);

  for(const [a,b] of intervals){
   const L=a*S+font*.65;
   const R=b*S-font*.65;
   const available=R-L;
   if(available<font*2.5)continue;

   let chosen=[];
   let total=0;
   let attempts=0;

   while(attempts<words.length*2){
    const word=words[index%words.length];
    const width=ctx.measureText(word).width;
    const extra=chosen.length?spacing:0;
    if(total+width+extra>available)break;
    chosen.push({word,width});
    total+=width+extra;
    index++;
    attempts++;
   }

   if(!chosen.length){
    let best=null;
    for(let j=0;j<words.length;j++){
     const candidate=words[(index+j)%words.length];
     const width=ctx.measureText(candidate).width;
     if(width<=available&&(!best||width>best.width)){
      best={word:candidate,width};
     }
    }
    if(!best)continue;
    chosen=[best];
    total=best.width;
    index++;
   }

   let cursor=(L+R-total)/2;

   for(const item of chosen){
    items.push({
     word:item.word,
     x:cursor+item.width/2,
     y:py,
     font,
     color:["#ffd9e5","#ffb0c7","#ff8eae","#f5c1d2"][items.length%4]
    });
    cursor+=item.width+spacing;
   }
  }
 }
}

function draw(time){
 ctx.clearRect(0,0,W,H);

 const elapsed=(time-startTime)/1000;
 const pulse=1+Math.sin(elapsed*2)*.007;

 ctx.save();
 ctx.translate(W/2,H*.54);
 ctx.scale(pulse,pulse);

 // ظل عميق أسفل القلب
 ctx.save();
 ctx.shadowColor="#ff145f";
 ctx.shadowBlur=24;
 ctx.globalAlpha=.45;

 for(const p of items){
  ctx.font=`bold ${p.font}px Georgia`;
  ctx.textAlign="center";
  ctx.textBaseline="middle";
  ctx.fillStyle="#5b0029";
  ctx.fillText(p.word,p.x+13,p.y+18);
 }
 ctx.restore();

 // جسم القلب: طبقات الكلمات المتراكبة
 const layers=24;

 for(let layer=layers;layer>=1;layer--){
  const progress=layer/layers;
  const dx=layer*.48;
  const dy=layer*.68;

  const shade=Math.round(35+progress*65);

  ctx.save();
  ctx.globalAlpha=.98;

  for(const p of items){
   ctx.font=`bold ${p.font}px Georgia`;
   ctx.textAlign="center";
   ctx.textBaseline="middle";

   ctx.fillStyle=`rgb(${shade+65},${Math.max(8,shade-28)},${Math.max(20,shade+5)})`;
   ctx.shadowColor="#8e003e";
   ctx.shadowBlur=layer===1?3:0;

   ctx.fillText(p.word,p.x+dx,p.y+dy);
  }
  ctx.restore();
 }

 // السطح الأمامي للقلب
 for(const p of items){
  ctx.font=`bold ${p.font}px Georgia`;
  ctx.textAlign="center";
  ctx.textBaseline="middle";

  ctx.fillStyle=p.color;
  ctx.shadowColor="#ff3978";
  ctx.shadowBlur=5;
  ctx.fillText(p.word,p.x,p.y);
 }

 // لمعة ناعمة على الوجه
 ctx.shadowBlur=0;
 ctx.restore();

 requestAnimationFrame(draw);
}

window.addEventListener("resize",resize);
resize();
requestAnimationFrame(draw);
</script>
</body>
</html>
