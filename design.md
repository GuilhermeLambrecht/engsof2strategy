# Design dos slides — prompts para o Claude Design

> Prompts padronizados para montar os 13 slides da apresentação **"O Seu Valdir e a parafusadeira"** (padrão Strategy).
> As falas de cada slide estão em `historia.md`. Este arquivo cuida só do **visual**.

---

## 1. Como usar (passo a passo)

1. Abre o **Claude Design** e cria um projeto novo de apresentação.
2. Cola o **Prompt mestre** (seção 4). Ele define o formato, o estilo e as regras de todos os slides.
3. Depois cola os prompts **um slide por vez**, na ordem (seção 5). Cada prompt já repete o essencial do estilo para não "perder a mão".
4. A cada slide gerado, passa pelo **Checklist do slide** (seção 2). Se algo falhar, usa os **prompts de correção** (seção 7).
5. Anota na **Tabela de controle** (seção 6) o status e a fonte de cada imagem. Isso vai para o README.
6. No final, exporta tudo em **PDF** e salva em `slides/` dentro deste repositório.

> 💡 Dica: se o Claude Design desenhar o Seu Valdir diferente de um slide para o outro, cola de novo o bloco **Personagem** da seção 3 junto com o prompt do slide.

---

## 2. Regras que TODO slide tem que cumprir (checklist)

Antes de aceitar um slide, confere:

- [ ] Tem **no máximo 1 palavra** visível (a palavra definida para aquele slide, ou nenhuma).
- [ ] **Nenhum texto escondido** na imagem: sem marca na parafusadeira, sem letreiro, sem rótulo no estojo, sem número no parafuso, sem placa na casa, sem etiqueta na embalagem.
- [ ] A palavra **"Strategy" só aparece no slide 10**.
- [ ] Sem código, sem diagrama UML, sem setas com legenda, sem balão de fala com texto.
- [ ] O Seu Valdir está **igual** aos outros slides (boné, bigode, camisa, cinto).
- [ ] A parafusadeira está **igual** aos outros slides (laranja com preto).
- [ ] A cena se entende **sem explicação escrita** (a explicação é a tua fala).

> ⚠️ O professor avisou: slide que descumprir a regra de texto é **desconsiderado na avaliação**.

---

## 3. Identidade visual fixa (não muda em nenhum slide)

### Formato
- Proporção **16:9**, slide inteiro ocupado pela ilustração (sem bordas brancas, sem moldura).

### Estilo
- **Ilustração digital flat/semi-flat**, traço limpo, cantos arredondados, sombras suaves, cara de livro infantil moderno / explainer.
- Cenas simples, **um foco principal por slide**, fundo com pouca informação.

### Paleta
| Uso | Cor | Hex |
|---|---|---|
| Fundo principal | Creme | `#F5EFE6` |
| Destaque (parafusadeira, elementos-chave) | Laranja ferramenta | `#F28C28` |
| Contornos e textos | Azul petróleo escuro | `#1F3A5F` |
| Metal (pontas, parafusos, chaves) | Cinza aço | `#8A9BA8` |
| Problema / caos | Vermelho tijolo | `#D64545` |
| Solução / sucesso | Verde oliva | `#6B9E5A` |

### Personagem — Seu Valdir (copiar igual sempre)
> Homem brasileiro de uns 55 anos, pele morena clara, **bigode grisalho cheio**, sobrancelhas grossas, **boné azul-marinho**, **camisa xadrez azul e branca** com mangas dobradas, calça jeans, **cinto de ferramentas de couro marrom**, botina marrom. Expressão simpática.

### Objeto principal — a parafusadeira (copiar igual sempre)
> Parafusadeira a bateria compacta, **corpo laranja `#F28C28` com detalhes pretos**, bateria preta embaixo do cabo, **sem nenhuma marca, logo ou texto**. As pontas são pequenas, prateadas, todas com a **mesma base sextavada**.

### A palavra do slide
- Fonte **sans-serif bold condensada** (ex.: Bebas Neue, Anton ou Oswald Bold).
- Grande (ocupa ~15% da altura do slide), **canto inferior esquerdo**, cor azul petróleo `#1F3A5F` (ou creme `#F5EFE6` se o fundo da cena for escuro).
- **Nenhum outro texto** no slide.

---

## 4. Prompt mestre (colar primeiro, uma vez)

```
Vou criar uma apresentação de 13 slides em formato 16:9. É um trabalho da faculdade em que eu conto uma história sem texto: os slides só mostram a cena, e quem explica sou eu falando.

REGRAS ABSOLUTAS (valem para todos os slides):
- Cada slide tem no máximo UMA palavra visível. Vou te dizer qual em cada slide. Quando eu disser "nenhuma", o slide não tem texto algum.
- NADA de texto dentro das ilustrações: sem marcas, logos, letreiros, rótulos, etiquetas, números em objetos, placas, balões de fala com texto, legendas, setas com legenda, código ou diagramas.
- A ilustração ocupa o slide inteiro (full-bleed), sem moldura e sem bordas brancas.

ESTILO VISUAL (manter igual em todos os slides):
- Ilustração digital flat/semi-flat, traço limpo, cantos arredondados, sombras suaves, estilo explainer moderno.
- Paleta: fundo creme #F5EFE6, destaque laranja #F28C28, contornos azul petróleo #1F3A5F, metal cinza aço #8A9BA8, problema vermelho tijolo #D64545, solução verde oliva #6B9E5A.
- Um foco principal por cena, fundo simples.
- A palavra do slide (quando houver) fica no canto inferior esquerdo, grande (~15% da altura), fonte sans-serif bold condensada (Bebas Neue, Anton ou Oswald Bold), cor #1F3A5F (ou #F5EFE6 se o fundo for escuro).

PERSONAGEM RECORRENTE — Seu Valdir (sempre igual):
Homem brasileiro de uns 55 anos, pele morena clara, bigode grisalho cheio, sobrancelhas grossas, boné azul-marinho, camisa xadrez azul e branca com mangas dobradas, calça jeans, cinto de ferramentas de couro marrom, botina marrom, expressão simpática.

OBJETO RECORRENTE — a parafusadeira (sempre igual):
Parafusadeira a bateria compacta, corpo laranja #F28C28 com detalhes pretos, bateria preta, sem nenhuma marca ou texto. As pontas são pequenas, prateadas e todas têm a mesma base sextavada.

Agora vou te passar os slides um por um. Não crie nenhum slide antes de eu mandar o prompt dele.
```

---

## 5. Prompts por slide

> Formato padrão de cada bloco: **Momento** · **Palavra** · **Cena** (resumo para ti) · **Prompt** (colar no Claude Design) · **Conferir** (o que costuma dar errado naquele slide).

---

### Slide 01 — Momento 1: Personagem e cenário
- **Palavra:** nenhuma
- **Cena:** Seu Valdir chegando com a maleta na porta de uma casa.

```
Slide 1. Palavra: nenhuma (o slide não tem texto algum).
Cena: o Seu Valdir (mesmo personagem de sempre) de pé na frente da porta de uma casa simples e aconchegante, segurando uma maleta de ferramentas marrom, sorrindo, pronto para começar um serviço. Dia claro, fachada com plantas no vaso. Enquadramento de corpo inteiro, personagem levemente à direita do centro.
Sem número na casa, sem placa, sem caixa de correio com texto, nada escrito na maleta.
```
- **Conferir:** número da casa, capacho com escrita, etiqueta na maleta.

---

### Slide 02 — Momento 1: Personagem e cenário
- **Palavra:** `Fenda`
- **Cena:** um parafuso de fenda e uma chave de fenda, simples e tranquilo.

```
Slide 2. Palavra: "Fenda" (única palavra do slide, no canto inferior esquerdo).
Cena: close de um único parafuso grande de cabeça com fenda reta (um tracinho só), cravado em uma tábua de madeira clara, e ao lado uma chave de fenda clássica com cabo laranja #F28C28. Composição limpa, calma, muito espaço vazio no fundo creme. Passa a sensação de "simples, uma ferramenta só resolve".
Nenhum texto além da palavra "Fenda". Sem marca na chave.
```
- **Conferir:** a cabeça do parafuso tem que ser **fenda reta**, não cruz.

---

### Slide 03 — Momento 2: O problema
- **Palavra:** nenhuma
- **Cena:** vários parafusos de cabeças diferentes, a variedade crescendo.

```
Slide 3. Palavra: nenhuma (o slide não tem texto algum).
Cena: close de cima de vários parafusos grandes e prateados espalhados sobre uma bancada de madeira, cada um com uma cabeça diferente bem visível: fenda reta, cruz (Phillips), sextavado interno (Allen) e estrela de seis pontas (Torx), em tamanhos variados. Alguns parafusos novos parecem "chegando" na cena, dando sensação de que a variedade está aumentando. Iluminação de bancada.
Nenhum número, letra ou medida gravada nos parafusos.
```
- **Conferir:** as 4 cabeças precisam ser **claramente diferentes** entre si.

---

### Slide 04 — Momento 3: Tentativa ingênua nº 1 (herança)
- **Palavra:** `40`
- **Cena:** maleta abarrotada de chaves, cada uma com o próprio cabo; Seu Valdir curvado pelo peso.

```
Slide 4. Palavra: "40" (único texto do slide, no canto inferior esquerdo).
Cena: o Seu Valdir (mesmo personagem) caminhando curvado e suado, carregando com as duas mãos uma maleta enorme aberta e transbordando de chaves de fenda, chaves Phillips e chaves Allen, dezenas delas, todas com cabos laranja iguais e só a ponta diferente. Algumas chaves caindo da maleta. Expressão cansada. Toques de vermelho tijolo #D64545 para indicar o problema (ex.: gotas de suor, linhas de esforço).
Nenhum texto além de "40". Sem marcas nas chaves, sem etiquetas na maleta.
```
- **Conferir:** os **cabos precisam ser iguais** (é isso que mostra a repetição). Sem números nas chaves.

---

### Slide 05 — Momento 3: Tentativa ingênua nº 2 (if/else gigante)
- **Palavra:** `Tudo`
- **Cena:** canivete gigante e desajeitado, com tudo embutido, uma ponta quebrada.

```
Slide 5. Palavra: "Tudo" (única palavra do slide, no canto inferior esquerdo).
Cena: o Seu Valdir (mesmo personagem) segurando com dificuldade, com as duas mãos, um canivete multiferramenta gigantesco e exagerado, com dezenas de lâminas, pontas de chave e ferramentas abertas para todos os lados, quase do tamanho do tronco dele. Uma das pontas está quebrada e solta uma faísca. Expressão de frustração. Tom cômico. Toques de vermelho tijolo #D64545 na ponta quebrada.
Nenhum texto além de "Tudo". Sem marca ou logo no canivete (nada de cruz suíça nem escudo).
```
- **Conferir:** sem logo de marca no canivete (as IAs costumam colocar).

---

### Slide 06 — Momento 4: A virada
- **Palavra:** `Pontas`
- **Cena:** a parafusadeira e um estojo aberto cheio de pontas pequenas.

```
Slide 6. Palavra: "Pontas" (única palavra do slide, no canto inferior esquerdo).
Cena: sobre uma bancada limpa, a parafusadeira laranja (a mesma de sempre) deitada ao lado de um estojo aberto e organizado com cerca de 20 pontas pequenas prateadas enfileiradas, cada uma com uma ponta diferente (fenda, cruz, sextavada, estrela) e todas com a mesma base sextavada. Clima de alívio e organização, luz suave, leve brilho de destaque em volta da parafusadeira. Toque de verde oliva #6B9E5A no estojo.
Nenhum texto além de "Pontas". Sem marca, logo ou etiqueta na parafusadeira ou no estojo.
```
- **Conferir:** as pontas têm que parecer **todas do mesmo tamanho de base**; sem etiquetas no estojo.

---

### Slide 07 — Momento 4: A virada (o contrato comum)
- **Palavra:** `Encaixe`
- **Cena:** close da base sextavada da ponta entrando na parafusadeira.

```
Slide 7. Palavra: "Encaixe" (única palavra do slide, no canto inferior esquerdo).
Cena: close bem aproximado (macro) da frente da parafusadeira laranja, mostrando o encaixe sextavado. Uma ponta prateada está entrando nele, com a base sextavada em destaque. Atrás, levemente desfocadas, outras pontas diferentes esperando a vez, todas com a mesma base sextavada idêntica. Linhas suaves de movimento indicando o encaixe.
Nenhum texto além de "Encaixe". Sem marca na parafusadeira.
```
- **Conferir:** a **base sextavada** tem que ser o foco e estar igual em todas as pontas.

---

### Slide 08 — Momento 4: A virada (troca em tempo de execução)
- **Palavra:** `Troca`
- **Cena:** mão trocando a ponta com um guarda-roupa meio montado ao fundo.

```
Slide 8. Palavra: "Troca" (única palavra do slide, no canto inferior esquerdo).
Cena: o Seu Valdir (mesmo personagem) ajoelhado montando um guarda-roupa de madeira clara, que está pela metade (uma porta já colocada, dobradiças ainda soltas). Em primeiro plano, as mãos dele tirando uma ponta da parafusadeira laranja e colocando outra, com pequenas linhas de movimento rápido. A expressão dele é tranquila. Toque de verde oliva #6B9E5A para indicar que está tudo fluindo.
Nenhum texto além de "Troca". Sem manual de montagem com texto, sem caixa com rótulo.
```
- **Conferir:** caixas de móvel e manuais costumam vir com texto — pedir para remover.

---

### Slide 09 — Momento 4: A virada (estratégia nova)
- **Palavra:** `Novo`
- **Cena:** uma pontinha nova chegando numa embalagem, cabendo no mesmo encaixe.

```
Slide 9. Palavra: "Novo" (única palavra do slide, no canto inferior esquerdo).
Cena: uma pequena embalagem transparente (blister) sem nenhum texto, com uma ponta prateada de formato diferente das outras (ponta triangular), sendo aberta sobre a bancada. Ao lado, o estojo das pontas antigas e a parafusadeira laranja, intactos. A base da ponta nova é exatamente igual à das outras. Clima positivo, pequeno brilho de "novidade" em volta da ponta nova.
Nenhum texto além de "Novo". Embalagem sem rótulo, sem preço, sem código de barras.
```
- **Conferir:** embalagem **sem preço e sem código de barras**.

---

### Slide 10 — Momento 5: A revelação
- **Palavra:** `Strategy`
- **Cena:** a parafusadeira com uma ponta encaixada, em destaque, com o estojo ao lado. Tem que dar para **apontar** cada parte enquanto fala.

```
Slide 10. Palavra: "Strategy" (única palavra do slide, no canto inferior esquerdo).
Cena: composição de "herói", centralizada: a parafusadeira laranja de pé, com uma ponta encaixada, iluminada como um produto em destaque. À direita, o estojo aberto com as outras pontas enfileiradas. À esquerda, o Seu Valdir (mesmo personagem) de braços cruzados, sorrindo, satisfeito. Os três elementos (Seu Valdir, parafusadeira e estojo) bem separados e fáceis de apontar. Fundo creme com um halo suave atrás da parafusadeira.
Nenhum texto além de "Strategy". Sem setas, sem legendas, sem marcas.
```
- **Conferir:** é o **único** slide com a palavra "Strategy". Os três elementos precisam estar separados para tu apontar durante a explicação.

---

### Slide 11 — Momento 6: A moral (software de verdade)
- **Palavra:** nenhuma
- **Cena:** ícones de formas de pagamento e uma lista sendo ordenada, todos "encaixando" num mesmo ponto.

```
Slide 11. Palavra: nenhuma (o slide não tem texto algum).
Cena em estilo de ícones flat: no centro, um carrinho de compras laranja #F28C28 com um encaixe sextavado na frente. Em volta, três "pontas" em formato de ícone esperando para encaixar: um cartão de crédito liso, um celular com a tela em branco e uma nota de dinheiro lisa (sem números nem desenhos). Na parte de baixo, separado, um ícone de barras verticais sendo reorganizadas da menor para a maior, também com um pequeno encaixe sextavado. Fundo creme, visual limpo.
Nenhum texto, nenhum número no cartão, nenhum logo de banco ou de meio de pagamento (nada de logo do Pix, Visa ou Mastercard).
```
- **Conferir:** número no cartão e logos de bandeira aparecem com frequência — remover.

---

### Slide 12 — Momento 6: A moral (quando usar)
- **Palavra:** `Quando?`
- **Cena:** uma balança pesando a parafusadeira com estojo contra uma única chave de fenda.

```
Slide 12. Palavra: "Quando?" (única palavra do slide, no canto inferior esquerdo; o ponto de interrogação faz parte da palavra).
Cena: uma balança de pratos antiga, dourada, no centro. Em um prato, a parafusadeira laranja com o estojo de pontas. No outro prato, uma única chave de fenda simples. A balança está quase equilibrada, sugerindo "depende da situação". Fundo creme, composição simétrica e limpa.
Nenhum texto além de "Quando?". Sem números ou marcas na balança.
```
- **Conferir:** a balança **não pode pender muito** para um lado (a mensagem é "depende").

---

### Slide 13 — Créditos (única exceção à regra de texto)
- **Palavra:** livre
- **Cena:** créditos com nomes e link do repositório.

```
Slide 13. Este é o slide de créditos, o ÚNICO que pode ter texto.
Layout: fundo creme #F5EFE6. À direita, o Seu Valdir (mesmo personagem) acenando, segurando a parafusadeira laranja. À esquerda, em azul petróleo #1F3A5F, fonte sans-serif bold condensada:
- Título: "Obrigado!"
- Nome: Guilherme Lambrecht
- Link do repositório: github.com/GuilhermeLambrecht/engsof2strategy
Visual limpo, bem legível.
```
- **Conferir:** nome e link escritos certinho, sem erro de letra (IA às vezes troca letras em texto).

---

## 6. Tabela de controle (status + fontes das imagens)

> Preenche conforme for gerando. A coluna **Fonte** vai direto para o README (o professor exige as fontes das imagens).

| Slide | Momento | Palavra | Status | Fonte da imagem |
|---|---|---|---|---|
| 01 | Cenário | — | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 02 | Cenário | Fenda | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 03 | Problema | — | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 04 | Tentativa ingênua | 40 | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 05 | Tentativa ingênua | Tudo | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 06 | Virada | Pontas | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 07 | Virada | Encaixe | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 08 | Virada | Troca | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 09 | Virada | Novo | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 10 | Revelação | Strategy | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 11 | Moral | — | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 12 | Moral | Quando? | ⬜ | Gerada por IA — Claude Design (data: __/__) |
| 13 | Créditos | livre | ⬜ | — |

Legenda de status: ⬜ não feito · 🟨 gerado, falta conferir · ✅ conferido e aprovado

> Se alguma imagem vier de outro lugar (foto do Unsplash/Pexels, ícone de outro site), troca a fonte pelo **link exato** da imagem.

---

## 7. Prompts de correção (quando der errado)

**Apareceu texto, marca ou número na imagem:**
```
Remova todo e qualquer texto, letra, número, marca ou logo da ilustração deste slide. A única coisa escrita no slide deve ser a palavra "[PALAVRA]" no canto inferior esquerdo. Mantenha todo o resto igual.
```

**O Seu Valdir ficou diferente:**
```
O personagem deste slide precisa ser exatamente o mesmo dos slides anteriores: homem brasileiro de uns 55 anos, pele morena clara, bigode grisalho cheio, sobrancelhas grossas, boné azul-marinho, camisa xadrez azul e branca com mangas dobradas, calça jeans, cinto de ferramentas de couro marrom, botina marrom. Ajuste só o personagem, mantenha a cena.
```

**A parafusadeira ficou diferente:**
```
A parafusadeira precisa ser igual à dos outros slides: compacta, a bateria, corpo laranja #F28C28 com detalhes pretos, bateria preta, sem nenhuma marca ou texto. Ajuste só a parafusadeira.
```

**A palavra saiu no lugar ou estilo errado:**
```
Coloque a palavra "[PALAVRA]" no canto inferior esquerdo, grande (cerca de 15% da altura do slide), em fonte sans-serif bold condensada (Bebas Neue, Anton ou Oswald Bold), cor #1F3A5F. Não adicione nenhum outro texto.
```

**A cena ficou poluída:**
```
Simplifique a cena: mantenha só o elemento principal ([ELEMENTO]) em destaque, reduza os objetos do fundo e deixe mais espaço vazio no fundo creme #F5EFE6.
```

---

## 8. Exportação final

- Exportar os 13 slides em **PDF** (16:9).
- Salvar como `slides/strategy-parafusadeira.pdf` neste repositório.
- Abrir o PDF e conferir de novo, slide por slide, a regra de **no máximo 1 palavra** — às vezes a exportação mostra textos que estavam escondidos atrás de elementos.
