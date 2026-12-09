# jellyfin-themes

Themes CSS para Jellyfin — visual moderno, centralizado.

## Temas

### `netflix-style/theme.css`

Interface estilo Netflix: fundo escuro, cards com hover suave, vermelho `#E50914`, tipografia limpa.

**Compatível com:** Jellyfin 12.x (ZimaOS)

**Instalação:**

1. **Servidor → Configurações → Marcação (Branding)**
2. Cole o CSS em **Código CSS personalizado**
3. **Salvar**

```bash
curl -s https://raw.githubusercontent.com/digodps/jellyfin-themes/main/netflix-style/theme.css
```

## Variáveis

| Variável | Valor | Uso |
|---|---|---|
| `--accent` | `#e50914` | Vermelho Netflix |
| `--dark-bg` | `#0a0a0a` | Fundo |
| `--rounding` | `4px` | Bordas |

## Estrutura

```
├── netflix-style/theme.css
└── README.md
```
