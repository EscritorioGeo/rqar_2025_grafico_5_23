# Gráfico 5.23 — O₃

Gráfico interativo em Python + Plotly baseado diretamente no CSV fornecido.

## Dados

Arquivo: `Dd_grafico_5_23.csv`

Campos:

- `serie` — período da média móvel de 3 anos;
- `med_int` — Média Móvel (3 Anos);
- `Per_90` — percentil 90;
- `Per_10` — percentil 10.

Os valores com vírgula decimal são convertidos automaticamente.

## Configuração

- Período: `2000-2002` a `2023-2025`.
- Eixo Y: 0–200 µg/m³.
- Intervalo: 20 µg/m³.
- Faixa branca: Percentis 10/90.
- Linha preta: Média Móvel (3 Anos).
- Marcadores circulares.
- Fundo `#DDE9F4`.
- Eixo X inclinado em 45°.
- Tooltip interativo.
- Zoom.
- HTML autocontido.

## Arquivos

- `index.html`
- `Dd_grafico_5_23.csv`
- `gerar_grafico.py`
- `.github/workflows/pages.yml`
- `.nojekyll`
- `publicar_github.bat`
- `README.md`

## Instalação

```bash
pip install pandas plotly
```

## Gerar

```bash
python gerar_grafico.py
```

## Publicar no GitHub Pages

```bash
git init
git add .
git commit -m "Adicionar grafico 5.23 O3"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

No GitHub:

**Settings → Pages → Build and deployment → Source → GitHub Actions**

URL:

```text
https://SEU_USUARIO.github.io/SEU_REPOSITORIO/
```
