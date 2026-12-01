# Jornal de Ofertas

Site com a tabela de preços escalonados por caixa e um gerador de imagem no formato story (1080×1920) para enviar ofertas no WhatsApp. Abre em qualquer celular ou computador, sem login.

Endereço: https://thiagoawsjc.github.io/jornal-de-ofertas/

## Como usar

- **Montar story:** escolha até 8 produtos, ajuste título, faixa, validade e o seu contato, e toque em "Baixar / enviar story". No celular abre direto a lista de compartilhamento (escolha o WhatsApp). No computador, baixa o PNG.
- **Tabela de preços:** consulta de todos os produtos com preço de tabela, preço por degrau de caixas e desconto.

## Estrutura

- `index.html`: o site inteiro (HTML, CSS e JavaScript).
- `dados/produtos.json`: produtos, preços e textos do mês. É o único arquivo que muda todo mês.
- `img/<SKU>.webp`: fotos dos produtos (640 px). Os originais em alta ficam na pasta `imagens-produtos` do projeto.
- `dados/AAAA-MM-mes.json`: cópia histórica de cada mês.

## Atualização mensal

1. Enviar a planilha `ESCALONADAS <MÊS>.xlsx` (colunas SKU, NOME ITEM, Tabela, 01 CAIXA, 2 CAIXAS ACIMA, VARIEDADE).
2. Os produtos são casados com as fotos pelo SKU e gravados em `dados/produtos.json`.
3. O GitHub Pages publica a mudança em 1 a 2 minutos.

Atenção: o repositório é público, então preços e fotos ficam visíveis para quem tiver o endereço.
