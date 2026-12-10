# storm-night

Tema de noite tempestuosa com floresta escura para Jellyfin.

## Visual

Fundo de floresta escura com gradiente escuro no céu.

**Compatível com:** Jellyfin 12.x (ZimaOS)

## Instalação

1. **Servidor → Configurações → Marcação (Branding)**
2. Em **Aviso legal no login**, cole o script:
```html
<script>(function(){var s=document.getElementById('storm-night-gradient');if(s)s.remove();var o=document.createElement('div');o.id='storm-night-gradient';o.style.cssText='position:fixed!important;top:0!important;left:0!important;width:100vw!important;height:100vh!important;pointer-events:none!important;z-index:9000!important;background:linear-gradient(to bottom,rgba(2,2,4,0.75) 0%,rgba(2,2,4,0.15) 35%,rgba(2,2,4,0.03) 70%,transparent 100%)!important;';document.body.appendChild(o);})();</script>
```
3. Em **CSS Personalizado**, cole o CSS do tema (abaixo)
4. **Salvar**

### CSS Personalizado

Cole o conteúdo de `theme.css` no campo **CSS Personalizado**.

## Estrutura

```
├── theme.css
├── forest.jpg
└── README.md
```
