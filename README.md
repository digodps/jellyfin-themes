# jellyfin-themes

Themes CSS para Jellyfin — visual moderno, centralizado.

## Temas

### `netflix-style/theme.css`

Interface estilo Netflix: fundo escuro, cards com hover suave, vermelho `#E50914`, tipografia limpa.

**Compatível com:** Jellyfin 12.x (ZimaOS)

**Instalação:**

Jellyfin 12.x injeta o CSS personalizado num `<style>` inline, que não resolve `@import` de CSS externo. A solução usa dois campos:

1. **Servidor → Configurações → Marcação (Branding)**
2. Em **CSS Personalizado**, cole:
   ```
   @import url('https://cdn.jsdelivr.net/gh/digodps/jellyfin-themes@main/netflix-style/theme.css');
   ```
3. Em **Aviso legal no login**, cole:
   ```html
   <script>var l=document.createElement('link');l.rel='stylesheet';l.href='https://cdn.jsdelivr.net/gh/digodps/jellyfin-themes@main/netflix-style/theme.css';document.head.appendChild(l);</script>
   ```
4. **Salvar**

> **Por que dois campos?** O Jellyfin 12 salva o CSS em um `<style>` inline e navegadores não resolvem `@import` de CSS externo dentro de `<style>`. O script injeta um `<link>` stylesheet real no `<head>`, que funciona corretamente e persiste em todas as páginas.

Alternativamente, use o curl para ver o tema:

```bash
curl -s https://cdn.jsdelivr.net/gh/digodps/jellyfin-themes@main/netflix-style/theme.css
```

## Variáveis

| Variável | Valor | Uso |
|---|---|---|
| `--accent` | `#e50914` | Vermelho Netflix |
| `--accent-hover` | `#ff1a25` | Vermelho hover |
| `--dark-bg` | `#0a0a0a` | Fundo |
| `--card-bg` | `#141414` | Fundo dos cards |
| `--rounding` | `4px` | Bordas |

## Estrutura

```
├── netflix-style/theme.css
└── README.md
```
