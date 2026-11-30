# CONTEXTO — leia isto antes de ajudar

> Este arquivo é para o **agente de IA** que vai continuar ajudando neste trabalho.
> Ele resume o que foi pedido pelo professor, o que já foi decidido e o que ainda falta.
> Se você é o agente: leia tudo, depois leia `historia.md` e `design.md` antes de propor qualquer coisa.

---

## 1. Quem é o usuário e como falar com ele

- Aluno de **Engenharia de Software II** (Faculdades Senac RS).
- Fala português do Brasil, jeito informal e gaúcho ("tu", "tri", "bah"). Responda no mesmo tom, de forma clara e direta.
- Prefere explicação **bem específica e concreta**, com exemplos — ele pediu isso várias vezes.
- Ele entende código; a dificuldade dele foi com a **analogia**, não com o padrão.

## 2. O trabalho (resumo fiel do enunciado do professor)

**Tarefa:** escolher um padrão de projeto do GoF e apresentá-lo **contando uma história** — uma analogia do dia a dia em que o problema aparece, piora e é resolvido pela mesma ideia que o padrão usa no software. Não é para recitar definição.

**Padrão escolhido:** **Strategy** (categoria: **comportamental**).

**Datas:** apresentação e entrega em **01/12/2026 (terça-feira)**.

**Tempo:** mínimo **7 minutos**, máximo **20 minutos**. Todos os integrantes falam. **Proibido ler roteiro** — a história é contada, não lida. Depois tem perguntas do professor e dos colegas, que podem ir para qualquer integrante.

**Peso:** vale o mesmo que uma prova.

**Tamanho do grupo:** ainda não confirmado. Regra do professor: 1 pessoa = 1 padrão; 2 pessoas = 2 padrões da mesma categoria; 3 pessoas = 3 padrões da mesma categoria. Se o grupo crescer, os outros padrões têm que ser **comportamentais** também (ex.: State, Template Method, Command, Observer).

### A história precisa passar por 6 momentos, nesta ordem
1. **Personagem e cenário** — quem é, onde está, o que quer. Nada de software.
2. **O problema** — algo incomoda e piora conforme cresce.
3. **A tentativa ingênua** — o que o personagem faz primeiro e por que não se sustenta (= a solução **sem** o padrão).
4. **A virada** — a ideia que resolve, ainda dentro da analogia.
5. **A revelação** — o nome do padrão e a ligação de cada elemento da história com um elemento do padrão.
6. **A moral** — onde aparece em software de verdade, quando vale usar e quando atrapalha.

Teste do professor: alguém de fora da área ouve até o momento 4 e entende por que a solução é melhor.

### Regras dos slides (MUITO importantes — slide que quebrar é desconsiderado)
- **Sem texto.** No máximo **1 palavra por slide**. Número, sigla e nome próprio contam como palavra.
- Pode: fotos, desenhos, ícones, ilustrações, memes, imagens geradas por IA.
- **Não pode:** frases, tópicos, legendas, código, UML com nomes, prints com texto legível, imagens com texto embutido para burlar a regra.
- A palavra **"Strategy" só pode aparecer no slide da revelação**, e conta como a palavra daquele slide.
- Única exceção: **último slide (créditos)** com nomes dos integrantes e link do repositório.

### Originalidade
- A história tem que ser **original**.
- **Proibido** reaproveitar analogias do Refactoring Guru (para o Strategy: *ir ao aeroporto de ônibus/táxi/bicicleta* e o *app de navegação/rotas*).
- **Proibido** usar o exemplo do professor (açaí da Dona Neusa — Decorator).
- O **Decorator** não pode ser escolhido por ninguém.

### Entrega (repositório git)
O repositório deve conter:
- **README.md** com: a história escrita, a **tabela que liga cada elemento da história ao padrão**, **pontos fortes e fracos** do padrão, e as **fontes das imagens**.
- Os **slides em PDF**.
- **Não precisa de código.** Mas o aluno tem que saber explicar a situação **sem o padrão** e **com o padrão** usando o mesmo cenário da história.

### Critérios de avaliação
Entendimento do padrão (inclui responder perguntas com segurança) · qualidade da analogia (original, sem forçar) · narrativa (6 momentos, contada e não lida) · slides (regra de texto) · README · tempo (7–20 min).

## 3. O que já foi decidido

- **Padrão:** Strategy.
- **História escolhida:** **"O Seu Valdir e a parafusadeira"**. Seu Valdir é um marido de aluguel. Os parafusos foram ficando de vários tipos (fenda, cruz/Phillips, Allen, estrela/Torx). Primeiro ele carrega 40 chaves (herança), depois um canivete que faz tudo (if/else gigante), até descobrir a **parafusadeira com pontas intercambiáveis** — todas as pontas têm a mesma base sextavada (interface), a parafusadeira só gira (contexto) e a ponta faz o trabalho do jeito dela (estratégia concreta).
- **Por que essa e não outra:** foi testada antes uma história de cafeteria (kits de café que encaixam na bancada), mas o aluno achou forçada — na vida real cafeteria não tem esse encaixe. A parafusadeira funciona porque **o encaixe já existe na vida real** e todo mundo já viu. Não volte para a cafeteria.
- **Plano B** (só se o aluno pedir): câmera com lentes intercambiáveis (corpo = contexto, rosca = interface, lentes = estratégias).
- **Ferramenta dos slides:** o aluno vai montar no **Claude Design**, usando os prompts de `design.md`.
- **Ligação com a aula:** nos slides da aula o professor mostrou o problema do **estacionamento** (`ContaEstacionamento` com if/else → herança com `ContaVeiculoHorista` etc. → composição com a interface `CalculoValor` e `CalculoDiaria`). Aquilo **é o Strategy**. A história da parafusadeira segue a mesma evolução (canivete = if/else, 40 chaves = herança, parafusadeira com pontas = composição), e a moral cita o estacionamento de propósito.

## 4. Arquivos deste repositório

| Arquivo | Para que serve | Status |
|---|---|---|
| `CONTEXTO.md` | Este arquivo. Contexto para o agente. | ✅ pronto |
| `historia.md` | História completa, roteiro slide a slide com as falas, tabela de ligação, sem/com padrão, prós e contras, perguntas prováveis. Material de **estudo** do aluno. | ✅ pronto (revisar) |
| `design.md` | Prompts padronizados para gerar cada slide no Claude Design + identidade visual fixa + tabela de controle das fontes das imagens. | ✅ pronto |
| `README.md` | Entrega oficial para o professor. | ⏳ **falta fazer** |
| `slides/` (sugestão) | Colocar aqui o PDF final dos slides. | ⏳ falta |

Os PDFs do professor (aula e enunciado) estão na pasta de cima (`../`), fora do repositório, de propósito — não precisam ir para o git.

## 5. O que ainda falta (checklist)

- [ ] Revisar `historia.md` e ajustar falas para o jeito do aluno falar.
- [ ] Gerar os 13 slides no Claude Design com os prompts de `design.md`.
- [ ] Conferir cada slide contra a regra de texto (nenhuma marca, letreiro ou texto escondido na imagem).
- [ ] Preencher a tabela de **fontes das imagens** no `design.md` (ferramenta usada + data).
- [ ] Exportar os slides em **PDF** e colocar em `slides/`.
- [ ] Escrever o **README.md** final (ver seção 6).
- [ ] Ensaiar em voz alta 3 vezes com cronômetro (meta: ~10 a 12 min).
- [ ] Se for grupo: dividir as falas e escolher os outros padrões comportamentais.
- [ ] Subir no git e entregar o link.

## 6. Como o README.md final deve ser (quando o aluno pedir)

Estrutura sugerida:
1. Título + nome do padrão + categoria (comportamental) + integrantes.
2. **A história** — versão em texto corrido (pode partir da seção "História em texto corrido" de `historia.md`).
3. **Tabela de ligação** história ↔ padrão (copiar de `historia.md`).
4. **Sem o padrão x com o padrão** — explicação em palavras usando o mesmo cenário (o pseudocódigo pode entrar aqui, no README pode ter código; só os slides não podem).
5. **Onde aparece em software real** (checkout com formas de pagamento, `Comparator` do Java, estacionamento da aula).
6. **Pontos fortes e fracos.**
7. **Fontes das imagens** (da tabela do `design.md`).
8. Link/arquivo dos slides em PDF.
9. Referências: Refactoring Guru (https://refactoring.guru/pt-br/design-patterns/strategy), GoF (Gamma et al., 1994), Guerra — *Design Patterns com Java* (Casa do Código).

## 7. Cuidados para o agente

- Nunca coloque texto nos prompts de imagem além da palavra permitida daquele slide. Sempre reforce "sem texto, sem letras, sem logos, sem marcas".
- Não troque a palavra de cada slide sem avisar o aluno — elas estão amarradas às falas da `historia.md`.
- Não use as analogias proibidas (aeroporto, GPS/rotas, açaí).
- Se mexer na história, atualize **os três arquivos** para continuarem batendo (falas, palavras dos slides e prompts).
