# Jornal de Ofertas

Site com a tabela de preços escalonados por caixa e um gerador de imagem no formato story (1080×1920) para enviar ofertas no WhatsApp. Abre em qualquer celular ou computador, sem login.

Endereço: https://thiagoawsjc.github.io/jornal-de-ofertas/

## Como usar

- **Montar story:** escolha até 8 produtos, ajuste título, faixa, validade e o seu contato, e toque em "Baixar / enviar story". No celular abre direto a lista de compartilhamento (escolha o WhatsApp). No computador, baixa o PNG.
- **Atualizar:** botão ao lado do título. Recarrega o site com a versão, os preços, os lotes e os combos mais novos, sem pedir a senha de novo e sem perder os produtos escolhidos.
- **Tabela de preços:** consulta de todos os produtos com preço de tabela, preço por degrau de caixas e desconto, nos prazos de 7, 14, 21 e 28 dias (escolha um prazo ou veja todos).
- **Sem logotipos na arte:** os logos das marcas não aparecem no story, para sobrar espaço para os produtos (a cor do tema continua seguindo a marca).
- **Preços na arte:** cada degrau de caixas (1 cx, 2 cx ou +, a partir de N cx) aparece numa linha, um embaixo do outro, todos do mesmo tamanho. O mais em conta fica em amarelo com borda e preço em vermelho. Quando a planilha não traz o preço de 1 caixa, a linha "1 CX" usa o preço de tabela (o preço de tabela é o de 1 caixa).
- **Prazo na arte:** caixinhas 7/14/21/28 dias no story. Nenhuma marcada = preço da planilha, sem falar de prazo. Marcadas: os preços saem no menor prazo marcado, com "PAGAMENTO EM N DIAS" uma vez só, numa faixa no topo (não em cada item); os outros prazos do preço mais em conta saem numa linha menor em cada item.

- **ST na arte:** três opções junto dos prazos: Sem ST (padrão), Com ST (faixa "PREÇOS COM ST" no topo, ou junto do prazo) e Sem e com ST (os dois preços em cada caixinha).
- **ST na tabela:** coluna com o % de ST de cada produto e escolha entre "Sem e com ST", "Sem ST" ou "Com ST".

## Lotes com desconto (oportunidades)

- Na página do Claude (quem pode editar), cada produto da lista do story tem um botão **+** e a tabela tem a coluna "Oportunidade (lotes)". O + abre uma janela para cadastrar lotes: data de validade e preço com desconto (R$/kg, sem ST, como a planilha). Vários lotes por produto; dá para remover.
- Ficam no campo `lotes` do produto: `[{"validade":"AAAA-MM-DD","preco":9.49}]`.
- Na arte, o produto com lote ativo ganha a faixa "OPORTUNIDADE · VALIDADE CURTA" embaixo dos preços, com até 2 lotes (o de validade mais próxima primeiro). Caixinha "Oportunidades (lotes)" liga ou desliga, marcada por padrão.
- O lote some sozinho depois da data de validade. O preço do lote não muda com o prazo; com ST marcado sai com ST; produto com gramagem mostra o preço da unidade.
- **Cadastro direto no site:** o dono toca em "Liberar cadastro de lotes" uma vez e cola uma chave do GitHub (fine-grained, só o repositório `jornal-de-ofertas`, permissão Contents: Read and write). A chave fica em `dados/chave.enc.json`, criptografada com a senha dos preços. Assim, todos que entram com a senha veem o + e cadastram lotes, gravados em `dados/lotes.enc.json` (também criptografado). Lotes vencidos saem do arquivo na gravação seguinte. "Desligar o cadastro para todos" apaga o arquivo da chave. Se a senha vazar, apague a chave no GitHub e gere outra.

## Combos

- Cada combo tem 2 ou 3 produtos com preço próprio por prazo (7, 14, 21 e 28 dias), válido levando no mínimo 1 caixa de cada. Não altera o preço normal dos produtos. Só Marba muda com o prazo; Hans e Eder repetem o preço de 28 dias nos quatro prazos (30/12).
- Botão "Combos" junto das marcas, na lista do story e na tabela. Na arte, cada combo ocupa um lugar no encarte: faixa "COMBO", as duas fotos com "+" e o preço de cada produto. Prazo e ST seguem as caixinhas da arte.
- `dados/combos.enc.json`: tabela em uso, criptografada com a senha do site. `[{id, desc, itens:[{sku, tabela, p:{"7","14","21","28"}}, …]}]`, preços por kg, sem ST. Item sem `p` usa a tabela do produto menos o `desc` do combo (21/14/7 dias: -0,5/-1/-1,5%); se o produto não tem tabela, aparece só o desconto. Produto fora do banco leva `nome`, `marca`, `img` e `st` no próprio item.
- Tabela nova: gerar `dados/combos-entrada.json` com AES-256-GCM e uma chave aleatória nova (`{v, iv, data}`), publicar e abrir o site com `#combos=<chave em base64url>`. Quem abre com a senha grava a tabela para todos. A chave nunca vai para o repositório.

## Produtos novos e preços pelo site

- `dados/novos.json`: produtos do banco que ainda não estão no arquivo do mês (só nome, marca, categoria e foto, sem preço). Aparecem na tabela e no story junto com os outros; o arquivo do mês vale mais quando o mesmo SKU estiver nos dois.
- Com o cadastro liberado (mesma chave do GitHub dos lotes), quem entra com a senha edita no site nome, tabela, 1 cx, 2 cx, quantidade e preço a partir de N caixas (28 dias, sem ST). Fica em `dados/precos.enc.json`, criptografado com a senha, por SKU, e vale mais que o arquivo do mês.
- Faixas de caixas: `cx1` = 1 caixa; `cx2` = de 2 caixas até `extraQtd`-1 (ou "2 CX OU +" sem `extraQtd`); `extraPreco` = a partir de `extraQtd` caixas. `extraQtd` sem `extraPreco` só limita a faixa de 2 caixas ("2 A 5 CX").
- Escalonadas novas sem a senha: gerar `dados/escalonadas-entrada.json` com AES-256-GCM e uma chave aleatória nova (`{v, iv, data}`; conteúdo `{id, precos:{sku:{cx1,cx2,extraQtd,extraPreco}}, tabelaSeVazia:{sku:preço}, combos:[…]}`; `combos` é opcional e troca a lista inteira; `tabela:{sku:preço}` troca o preço de tabela; `base` é o id de uma entrada anterior incluída nesta, para não regravar as faixas e os combos se ela já foi aplicada), publicar e abrir o site com `#escalonadas=<chave em base64url>`. Quem abre com a senha apaga o preço por caixas de todos os produtos e grava só os da tabela nova; tabela e lotes não mudam. O mesmo `id` só é aplicado uma vez. A chave nunca vai para o repositório.
- Na lista do story, cada produto tem ✎ (editar item: nome, preços, marca, categoria, ST, peso da unidade, preço por unidade, no story, unidade, validade e informação da caixa) e + (lotes). Aparecem para quem pode cadastrar lotes.

## Datas nos produtos

- Na lista do story, cada quadradinho mostra junto do nome: **Atualizado** (última edição do item; lotes e "no story" não contam), **Escalonado** (última mudança no preço por caixas, só se o item tiver) e **Combo** (dia em que entrou o combo mais recente com o produto). O cartão do combo mostra **Incluído**. Sem data conhecida, não aparece nada.
- Campos: `atualizadoEm` e `escalonadoEm` no produto, `incluidoEm` no combo (AAAA-MM-DD). As edições pela página e os links de tabela nova gravam a data sozinhos. Quem gravar direto no banco da página do Claude precisa preencher os campos.
- No site, as datas das edições antigas são tiradas do histórico do repositório uma única vez, no primeiro acesso com senha e cadastro liberado (`montarDatas`, marca `_datas` em `precos.enc.json`).

## Preço da unidade e marcas sem prazo

- Preço da unidade = preço do kg × gramas ÷ 1000. Na tabela, a coluna "Un. (g)" tem uma caixinha (preço por unidade) e o peso da unidade em gramas, por produto. Produto com gramagem no nome já vem marcado (lista `GRAMAS` ou gramagem lida do nome). Na página com edição fica salvo para todos (campos `gramas` e `porUnidade`); no site, neste aparelho. Na arte sai com "UN".
- Hans e Eder: o preço por caixas não muda com o prazo (`MARCAS_SEM_PRAZO`). O preço de tabela muda, como nas outras marcas.

## ST (substituição tributária)

Os preços dos dados são sem ST. Preço com ST = preço (no prazo escolhido) × (1 + %ST), arredondado em centavos. O % de ST de cada SKU fica na lista `ST_PCT` do `index.html` (relação de 08/12/2026). Se um produto tiver o campo `st` nos dados, ele vale mais que a lista.

## Prazos

Os preços da planilha (tabela e escalonados) são para 28 dias. 7 dias = preço de 28 dias ÷ 1,015; 14 dias = 7 dias + 0,5%; 21 dias = 7 dias + 1%; 28 dias = 7 dias + 1,5% (o preço da planilha). Arredondado em centavos. Isso vale para o preço por caixas. O preço de tabela segue a tabela Rota SP: 21/14/7 dias = 28 dias menos 0,5/1/1,5%, em todas as marcas. A conta é feita no site, os dados continuam com o preço de 28 dias.

## Estrutura

- `index.html`: o site inteiro (HTML, CSS e JavaScript).
- `dados/produtos.enc.json`: produtos, preços e textos do mês, criptografados (AES-256-GCM, chave derivada da senha de acesso com PBKDF2). Sem a senha o arquivo não pode ser lido.
- `img/<SKU>.webp`: fotos dos produtos (640 px). Os originais em alta ficam na pasta `imagens-produtos` do projeto.
- Na tela de senha há a opção "Memorizar senha neste aparelho" (guarda só a chave derivada no navegador). Sem marcar, pede a senha a cada acesso. O link "Esquecer a senha neste aparelho" apaga. Ao recriptografar os dados, manter o mesmo salt para não pedir a senha de novo a quem memorizou.

## Atualização mensal

1. Enviar a planilha `ESCALONADAS <MÊS>.xlsx` (colunas SKU, NOME ITEM, Tabela, 01 CAIXA, 2 CAIXAS ACIMA, VARIEDADE).
2. Os produtos são casados com as fotos pelo SKU e gravados (criptografados) em `dados/produtos.enc.json`.
3. O GitHub Pages publica a mudança em 1 a 2 minutos.

Atenção: o repositório é público. Os preços ficam protegidos pela senha, mas o código e as fotos dos produtos continuam visíveis para qualquer pessoa.
