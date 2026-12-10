# storm-night

Tema de noite tempestuosa com floresta escura para Jellyfin.

## Visual

Fundo de floresta escura com raios de tempestade em posições aleatórias da tela.

**Compatível com:** Jellyfin 12.x (ZimaOS)

## Instalação

1. **Servidor → Configurações → Marcação (Branding)**
2. Em **Aviso legal no login**, cole:
```html
<script>(function(){var s=document.getElementById('jellyfin-storm-overlay');if(s)s.remove();var css=document.getElementById('jellyfin-storm-css');if(css)css.remove();var o=document.createElement('div');o.id='jellyfin-storm-overlay';o.style.cssText='position:fixed!important;top:0!important;left:0!important;width:100vw!important;height:100vh!important;pointer-events:none!important;z-index:10000!important;overflow:hidden!important;background:radial-gradient(ellipse at 20% 8%,rgba(10,10,20,0.1) 0%,transparent 35%),radial-gradient(ellipse at 70% 10%,rgba(8,8,18,0.05) 0%,transparent 30%);';var flashes=[];for(var i=0;i<5;i++){var f=document.createElement('div');f.id='storm-flash-'+i;var top=Math.round(Math.random()*80+5);var left=Math.round(Math.random()*80+5);f.style.cssText='position:absolute!important;top:'+top+'%!important;left:'+left+'%!important;width:'+Math.round(40+Math.random()*60)+'%!important;height:'+Math.round(30+Math.random()*70)+'%!important;pointer-events:none!important;background:radial-gradient(ellipse,rgba(200,210,255,0.05) 0%,transparent 60%);opacity:0;';o.appendChild(f);flashes.push({id:i,top:top,left:left,delay:(i*3.5+Math.random()*2).toFixed(1),duration:Math.round(5+i*1.5)});}document.body.appendChild(o);var s=document.createElement('style');s.id='jellyfin-storm-css';var css='@keyframes flash{0%,100%{opacity:0}}';for(var j=0;j<flashes.length;j++){css+='#storm-flash-'+flashes[j].id+'{animation:flash '+flashes[j].duration+'s ease-in-out infinite;animation-delay:'+flashes[j].delay+'s}';}s.textContent=css;document.head.appendChild(s);})();</script>
```
3. Em **CSS Personalizado**, cole o CSS do tema
4. **Salvar**

## Estrutura

```
├── theme.css
├── forest.jpg
└── README.md
```
