# 🍟 Electronia Cookmaster

App web para a airfryer **Electronia 12,6 L** (1800 W, 80–200 °C, espeto e cesto giratórios).
Escolhes o que vais cozinhar e vês o número do programa (P01–P12), a temperatura, o tempo e o peso mínimo/máximo,
num display de 3 dígitos igual ao do aparelho. Inclui a tabela do manual, receitas extra, temporizador e modo offline.

## Ficheiros

| Ficheiro | Para quê |
|---|---|
| `index.html` | A app completa (HTML + CSS + JS num só ficheiro) |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Permite «Adicionar ao ecrã principal» no telemóvel |
| `sw.js` | Guarda a app em cache para funcionar sem rede |
| `.github/workflows/pages.yml` | Publica automaticamente no GitHub Pages a cada push |
| `.nojekyll` | Diz ao GitHub Pages para servir os ficheiros tal como estão |

## Publicar no GitHub Pages

1. Cria um repositório novo, por exemplo `electronia-cookmaster`.
2. Envia estes ficheiros (incluindo a pasta escondida `.github`):
   ```bash
   cd electronia-cookmaster
   git init -b main
   git add .
   git commit -m "Electronia Cookmaster"
   git remote add origin https://github.com/dferreiramarques/electronia-cookmaster.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Em **Actions** vês o deploy a correr. No fim, a app fica em
   `https://dferreiramarques.github.io/electronia-cookmaster/`

> Alternativa sem Actions: em **Settings → Pages** escolhe *Deploy from a branch*, `main`, pasta `/ (root)`.

## Instalar no telemóvel

Abre o endereço no Chrome (Android) ou Safari (iPhone) e escolhe **Adicionar ao ecrã principal**.
Depois da primeira abertura funciona sem internet.

## Editar receitas

As receitas estão no array `R` dentro de `index.html`. Cada entrada tem:

```js
{e:'🍟', n:'Nome', c:'batatas', g:'300–700', t:[9,16], T:200, a:'cesto', s:'x', p:'P08',
 prep:'Preparação (opcional)', fim:'Como saber que está pronto (opcional)', tip:'Nota (opcional)'}
```

- `c` categoria: `batatas`, `carne`, `aves`, `peixe`, `legumes`, `snacks`, `forno`, `espeto`, `secar`
- `a` acessório: `cesto`, `espeto`, `grelha`, `forma`
- `s`: `m` = tabela do manual, `x` = receita extra
- `p`: programa a usar (omite para modo manual)

Depois de alterar, muda `VERSION` em `sw.js` (ex.: `cookmaster-v2`) para os telemóveis receberem a versão nova.

## Privacidade

Nada do que crias é enviado para servidores: os dados ficam no teu browser. Política de privacidade: <https://dferreiramarques.github.io/cookmaster/privacy.html>
