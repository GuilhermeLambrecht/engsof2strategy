# O Seu Valdir e a parafusadeira — padrão Strategy

> Material de estudo. Aqui está a história inteira, o roteiro de cada slide com o que falar,
> a ligação com o padrão, e as respostas para as perguntas mais prováveis.
> **Não é para decorar palavra por palavra** (é proibido ler na apresentação).
> Decora a **sequência das cenas** e a **ideia** de cada uma — olhando a imagem, tu lembra o que contar.

---

## 1. A ideia em uma frase

> A **parafusadeira** só sabe girar. Quem sabe lidar com cada tipo de parafuso é a **pontinha** encaixada na frente.
> Todas as pontas têm **a mesma base**, então qualquer uma encaixa, e dá para trocar em 2 segundos no meio do serviço.

Em termos de software: tens **várias maneiras de fazer a mesma tarefa**. Em vez de uma classe saber todas (com um monte de `if`), cada maneira vira uma **peça separada** que segue o **mesmo contrato**. Quem faz o serviço só guarda a peça escolhida e manda ela executar. Dá para **trocar a peça com o programa rodando** e **criar peça nova sem mexer nas outras**.

**Diferença para "componentes" de frontend:** componentes juntam várias peças diferentes ao mesmo tempo para montar uma tela. No Strategy existe **um encaixe só**, para **uma tarefa só**, com **uma peça encaixada por vez**, e várias peças possíveis para aquela mesma tarefa.

---

## 2. A história em texto corrido

*(Esta versão serve de base para o README.)*

O Seu Valdir trabalha de marido de aluguel. Ele vai na casa das pessoas montar móvel, instalar prateleira, trocar tomada. Quando começou, quase todo parafuso era de fenda, aquele de tracinho reto, e uma chave de fenda resolvia tudo.

Só que o mundo mudou. Móvel de loja passou a vir com parafuso Allen (sextavado). Eletrônico, com parafuso estrela. Tomada, com parafuso em cruz (Phillips). E cada tipo em vários tamanhos. Cada serviço pedia uma ferramenta diferente.

A primeira solução dele foi comprar uma chave para cada tipo e cada tamanho: quarenta chaves. Só que cada chave tinha o seu próprio cabo. Ele carregava quarenta cabos iguais só porque a pontinha mudava. A maleta pesava quinze quilos, e se esquecesse a chave certa em casa, o serviço parava.

Então ele tentou o contrário: comprou uma ferramenta que fazia tudo, com todas as pontas embutidas, tipo um canivete gigante. Ficou pesada e desajeitada. Quando a ponta em cruz quebrou, a ferramenta inteira foi para o conserto e ele ficou sem nenhuma. E quando apareceu um parafuso de um tipo que ela não tinha, a única saída era comprar outra ferramenta inteira.

Até que ele descobriu a parafusadeira com pontas. Uma ferramenta só, com motor, cabo e bateria, e um estojinho de pontas pequenas: fenda, cruz, Allen, estrela, em vários tamanhos. O segredo é que todas as pontas têm a mesma base sextavada e encaixam no mesmo lugar. A parafusadeira nem sabe que parafuso é aquele: ela só gira. Quem sabe lidar com o parafuso é a ponta.

Montando um guarda-roupa, as portas eram com parafuso em cruz e as dobradiças eram Allen. Ele tirava uma ponta e colocava a outra em dois segundos, sem largar a ferramenta e sem parar o serviço. E quando apareceu um tipo de parafuso que ele nunca tinha visto, ele comprou uma pontinha de cinco reais com a mesma base. A parafusadeira continuou igual, e as outras pontas também.

O que o Seu Valdir descobriu é o padrão de projeto **Strategy**.

---

## 3. Roteiro slide a slide

**Legenda:** 🖼️ = o que aparece na tela · 🔤 = a única palavra do slide · 🗣️ = o que tu fala · 🎯 = por que o slide existe

### 🎬 Momento 1 — Personagem e cenário (~1 min)

#### Slide 1
- 🖼️ Um senhor com maleta de ferramentas na porta de uma casa.
- 🔤 *(nenhuma)*
- 🗣️ *"Esse é o Seu Valdir. Ele trabalha de marido de aluguel: vai na casa das pessoas montar móvel, instalar prateleira, trocar tomada."*
- 🎯 Apresentar o personagem. Nada de software.

#### Slide 2
- 🖼️ Um parafuso com tracinho reto e uma chave de fenda.
- 🔤 **Fenda**
- 🗣️ *"Quando ele começou, quase todo parafuso era de fenda, aquele de tracinho reto. Uma chave de fenda resolvia tudo."*
- 🎯 Mostrar que no começo **só existia uma maneira** de fazer a tarefa. Essa ideia vai crescer.

### 🎬 Momento 2 — O problema (~1 min)

#### Slide 3
- 🖼️ Close de vários parafusos com cabeças diferentes: fenda, cruz, sextavado, estrela.
- 🔤 *(nenhuma)*
- 🗣️ *"Só que o mundo mudou. Móvel de loja vem com parafuso sextavado, o Allen. Eletrônico vem com parafuso estrela. Tomada vem com parafuso em cruz, o Phillips. E cada um tem vários tamanhos. Cada serviço pedia uma ferramenta diferente."*
- 🎯 A **mesma tarefa** (apertar parafuso) passou a ter **várias maneiras** de ser feita.

### 🎬 Momento 3 — As tentativas ingênuas (~2 min)

#### Slide 4
- 🖼️ Maleta abarrotada de chaves; o Seu Valdir curvado de tão pesada.
- 🔤 **40**
- 🗣️ *"A primeira solução dele foi comprar uma chave para cada tipo e cada tamanho. Quarenta chaves. Só que repara: cada chave tem o seu próprio cabo. Ele está carregando quarenta cabos iguais só porque a pontinha muda. A maleta pesa quinze quilos. E se esqueceu a chave certa em casa, o serviço para."*
- 🎯 **Sem padrão nº 1 = herança.** Uma classe inteira para cada variação, repetindo tudo (o cabo) só para mudar um detalhe (a ponta). É o que o professor mostrou no estacionamento: `ContaVeiculoHorista`, `ContaVeiculoDiarista`, `ContaMotocicletaHorista`...

#### Slide 5
- 🖼️ Um canivete gigante, com dezenas de lâminas e pontas abertas, desajeitado.
- 🔤 **Tudo**
- 🗣️ *"Aí ele tentou o contrário: comprou uma ferramenta que faz tudo, com todas as pontas embutidas. Ficou pesada e desajeitada. Quando a ponta em cruz quebrou, a ferramenta inteira foi para o conserto, e ele ficou sem nenhuma. E quando apareceu um parafuso de um tipo que ela não tinha? Teria que comprar outra ferramenta inteira."*
- 🎯 **Sem padrão nº 2 = classe com `if/else` gigante.** Tudo dentro de uma coisa só. Para acrescentar um jeito novo, tem que mexer nela (ou trocar ela inteira), e se uma parte quebra, afeta o resto. É o primeiro código do estacionamento da aula.

### 🎬 Momento 4 — A virada (~2 min) — o coração da apresentação, falar devagar

#### Slide 6
- 🖼️ Uma parafusadeira e, ao lado, um estojinho aberto cheio de pontas.
- 🔤 **Pontas**
- 🗣️ *"Até que ele descobriu a parafusadeira com pontas. Uma ferramenta só: motor, cabo, bateria. E um estojinho com pontas pequenas: fenda, cruz, Allen, estrela, em vários tamanhos."*
- 🎯 Apresentar a solução: **uma** ferramenta + **várias** peças pequenas e trocáveis.

#### Slide 7
- 🖼️ Close da base sextavada da ponta entrando na parafusadeira.
- 🔤 **Encaixe**
- 🗣️ *"O segredo é que todas as pontas têm a mesma base. Qualquer uma encaixa no mesmo lugar. E a parafusadeira nem sabe que parafuso é aquele: ela só sabe girar. Quem sabe lidar com o parafuso é a ponta. A parafusadeira gira, e a ponta faz o trabalho do jeito dela."*
- 🎯 O **contrato comum** (interface) e a **delegação**: a parafusadeira não decide nada, só repassa o giro.

#### Slide 8
- 🖼️ Mão trocando a ponta; um guarda-roupa meio montado ao fundo.
- 🔤 **Troca**
- 🗣️ *"Montando um guarda-roupa: as portas são com parafuso em cruz, as dobradiças são Allen. Ele tira uma ponta e coloca a outra, em dois segundos, sem largar a ferramenta e sem parar o serviço."*
- 🎯 Trocar a estratégia **em tempo de execução**, sem trocar o objeto principal. (Com as 40 chaves, teria que trocar a ferramenta inteira.)

#### Slide 9
- 🖼️ Uma pontinha nova, de formato diferente, chegando numa embalagem.
- 🔤 **Novo**
- 🗣️ *"Apareceu um tipo de parafuso que ele nunca tinha visto? Ele compra uma pontinha de cinco reais com a mesma base. A parafusadeira continua igual, e as outras pontas também. Nada do que ele já tinha precisou mudar."*
- 🎯 Nova estratégia **sem alterar o que já existe** (princípio aberto/fechado).

> ✅ **Pausa opcional:** *"Faz sentido por que isso é melhor que as quarenta chaves e que o canivete?"*
> Esse é o teste do professor: alguém de fora da área tem que ter entendido até aqui.

### 🎬 Momento 5 — A revelação (~2 a 3 min)

#### Slide 10
- 🖼️ A parafusadeira com uma ponta encaixada, em destaque, e o estojo ao lado.
- 🔤 **Strategy**
- 🗣️ *"O que o Seu Valdir descobriu tem nome: é o padrão de projeto **Strategy**, um padrão comportamental do GoF."*
- Depois, **apontando para a imagem**, liga cada parte da história ao padrão (tabela da seção 4):
  - *(aponta a parafusadeira)* "A parafusadeira é o **Contexto**: faz a parte comum, girar, e não sabe o tipo do parafuso."
  - *(aponta a base da ponta)* "Essa base que toda ponta tem é a **interface Strategy**: o contrato que toda estratégia cumpre."
  - *(aponta o estojo)* "Cada ponta é uma **estratégia concreta**."
  - "A ponta encaixada agora é a **referência** que o contexto guarda. Girar e deixar a ponta trabalhar é **delegar**."
  - "O Seu Valdir escolhendo a ponta é o **cliente** escolhendo a estratégia. Trocar no meio do guarda-roupa é trocar **em tempo de execução**."
  - "E as tentativas do começo: as quarenta chaves são a **herança**, e o canivete é o **if/else gigante**."

### 🎬 Momento 6 — A moral (~2 min)

#### Slide 11
- 🖼️ Ícones de cartão de crédito, celular e nota de dinheiro + uma lista de barras sendo ordenada (sem texto).
- 🔤 *(nenhuma)*
- 🗣️ *"E no software? No checkout de uma loja online, o carrinho é a parafusadeira, e cartão, Pix pelo celular e dinheiro são as pontas: todos cumprem o mesmo contrato, 'pagar esse valor'. No Java, quando tu ordena uma lista, passa um Comparator: o algoritmo de ordenação é o mesmo, e o jeito de comparar, por nome ou por preço, é a ponta. E lembram do estacionamento da aula? A ContaEstacionamento era a parafusadeira, o CalculoValor era a base sextavada, e o cálculo por diária ou por quinze minutos eram as pontas. Era Strategy."*
- 🎯 Mostrar que existe no mundo real **e** amarrar com a aula do professor.

#### Slide 12
- 🖼️ Uma balança.
- 🔤 **Quando?**
- 🗣️ *"Vale usar quando tu tem várias maneiras de fazer a mesma tarefa, e elas podem crescer ou precisam ser trocadas na hora. Cada jeito fica separado, dá para criar um novo sem mexer nos outros, e dá para testar cada um sozinho. Mas atrapalha quando só existem dois jeitos que nunca mudam: se o Seu Valdir só usasse parafuso de fenda, comprar parafusadeira com estojo seria exagero, um 'se' resolvia. Além disso, quem escolhe precisa saber qual ponta usar, e todas as pontas precisam caber na mesma base: se uma ponta precisar de algo que as outras não usam, o contrato começa a ficar estranho."*

#### Slide 13
- 🖼️ Créditos: nomes dos integrantes e link do repositório (aqui pode ter texto).
- 🗣️ *"É isso, obrigado! Estamos abertos a perguntas."*

### ⏱️ Tempo

| Momento | Slides | Tempo |
|---|---|---|
| 1. Cenário | 1–2 | ~1 min |
| 2. Problema | 3 | ~1 min |
| 3. Tentativas ingênuas | 4–5 | ~2 min |
| 4. Virada | 6–9 | ~2 min |
| 5. Revelação | 10 | ~2,5 min |
| 6. Moral | 11–12 | ~2 min |
| **Total** | | **~10,5 min** (limite: 7 a 20) |

**Se for em grupo de 3:** pessoa 1 = slides 1–5 · pessoa 2 = slides 6–9 · pessoa 3 = slides 10–12. Todos precisam entender tudo (as perguntas vão para qualquer um).

---

## 4. Tabela de ligação: história ↔ padrão

| Na história | No padrão |
|---|---|
| A **parafusadeira**, que só sabe girar e não sabe o tipo do parafuso | **Contexto** (*Context*): faz a parte comum e delega o resto |
| A **base sextavada** que toda ponta tem | **Interface Strategy**: o contrato que toda estratégia cumpre |
| **Cada ponta** (fenda, cruz, Allen, estrela) | **Estratégias concretas** (*Concrete Strategies*) |
| A ponta que está encaixada agora | O Contexto guarda uma **referência** para a estratégia atual |
| A parafusadeira gira e a ponta faz o trabalho | O Contexto **delega** a execução para a estratégia |
| O **Seu Valdir** escolhendo a ponta conforme o parafuso | O **cliente** escolhe qual estratégia usar |
| Trocar a ponta no meio do guarda-roupa | Trocar a estratégia **em tempo de execução** |
| Ponta nova de R$ 5 sem mudar nada | Nova estratégia **sem alterar código existente** (aberto/fechado) |
| As **40 chaves**, cada uma com o seu cabo | **Sem padrão:** herança, uma classe por variação, código repetido, sem troca em tempo de execução |
| O **canivete** com tudo embutido | **Sem padrão:** uma classe com `if/else` gigante |

---

## 5. Sem o padrão x com o padrão (no mesmo cenário)

**Isto não vai nos slides** (slide não pode ter código). Serve para tu entender e para o README.

### Sem o padrão — o canivete (`if/else`)
```
class Canivete {
    parafusar(parafuso) {
        se parafuso.tipo == "fenda"    → gira com lâmina reta
        senão se tipo == "cruz"        → gira com ponta em cruz
        senão se tipo == "allen"       → gira com ponta sextavada
        senão se tipo == "estrela"     → ...
        // tipo novo? tem que abrir e mexer nesta classe
    }
}
```
Problemas: a classe cresce para sempre, mexer num `se` pode quebrar outro, difícil de testar.

### Sem o padrão — as 40 chaves (herança)
```
class Chave { cabo; segurar(); parafusar(); }
class ChaveFenda   extends Chave { parafusar() {...} }
class ChaveCruz    extends Chave { parafusar() {...} }
class ChaveAllen   extends Chave { parafusar() {...} }
// ... uma classe para cada tipo e tamanho
```
Problemas: explosão de classes, repetição, e para "trocar de ponta" tem que trocar o objeto inteiro.

### Com o padrão — a parafusadeira com pontas (Strategy)
```
interface Ponta {                       // a base sextavada
    aplicar(parafuso)
}
class PontaFenda   implements Ponta { aplicar(p) {...} }
class PontaCruz    implements Ponta { aplicar(p) {...} }
class PontaAllen   implements Ponta { aplicar(p) {...} }

class Parafusadeira {                   // o contexto
    ponta: Ponta
    trocarPonta(nova: Ponta) { ponta = nova }
    parafusar(p) { ponta.aplicar(p) }   // só delega
}

// cliente (o Seu Valdir)
parafusadeira.trocarPonta(new PontaCruz())
parafusadeira.parafusar(portaDoGuardaRoupa)
parafusadeira.trocarPonta(new PontaAllen())
parafusadeira.parafusar(dobradica)
```

### Mesma coisa no exemplo da aula (estacionamento)
| Estacionamento (aula) | Parafusadeira |
|---|---|
| `ContaEstacionamento` | Parafusadeira (contexto) |
| `CalculoValor` (interface) | Base sextavada |
| `CalculoDiaria`, `Calculo15Minutos` | Pontas |
| `valorConta(calculo)` → `calculo.calcular(...)` | Girar → a ponta trabalha |
| if/else com `instanceof` | Canivete |
| `ContaVeiculoHorista`, `ContaVeiculoDiarista`... | 40 chaves |

---

## 6. Onde aparece em software de verdade

- **Formas de pagamento** num checkout: cartão, Pix, boleto — todos implementam "pagar valor".
- **`Comparator` no Java**: `lista.sort(comparador)` — mesmo algoritmo de ordenação, critério trocável.
- **Cálculo de frete**: diferentes regras de transportadora com o mesmo contrato "calcular frete".
- **Compactação/exportação de arquivos**: salvar em ZIP, RAR, PDF, PNG...
- **Autenticação** (ex.: biblioteca Passport.js do Node, que chama cada forma de login literalmente de *strategy*: login com senha, Google, GitHub).
- **Estacionamento da aula** (`CalculoValor`).

---

## 7. Pontos fortes e fracos

### ✅ Fortes
- **Acaba com o `if/else` gigante**: cada jeito de fazer fica isolado na sua classe.
- **Aberto/fechado**: jeito novo = classe nova, sem mexer nas que já existem.
- **Troca em tempo de execução**: muda o comportamento com o programa rodando.
- **Testes mais fáceis**: cada estratégia é testada sozinha.
- **Composição em vez de herança**: evita explosão de subclasses e repetição.

### ❌ Fracos / quando atrapalha
- **Exagero para poucos casos fixos**: com 2 jeitos que nunca mudam, um `if` resolve e o padrão só cria classes a mais.
- **O cliente precisa conhecer as diferenças** entre as estratégias para escolher a certa (o Seu Valdir precisa saber qual ponta usar).
- **Todas precisam caber no mesmo contrato**: se uma estratégia precisa de dados que as outras não usam, a interface fica inchada ou recebe parâmetros inúteis.
- **Mais objetos e arquivos** para gerenciar.
- **Em linguagens com funções/lambdas**, muitas vezes basta passar uma função em vez de criar uma classe para cada estratégia.

---

## 8. Perguntas prováveis e como responder

**"Qual a diferença entre Strategy e State?"**
No Strategy, **quem usa escolhe** a estratégia, e as estratégias não se conhecem (a ponta Allen não sabe que existe a ponta cruz). No State, o **próprio objeto muda de estado sozinho** conforme as coisas acontecem, e os estados sabem para qual estado ir depois (ex.: pedido "aguardando → pago → enviado").

**"E para o Template Method?"**
O Template Method usa **herança**: a estrutura do algoritmo é fixa na classe-mãe e as subclasses preenchem alguns passos. O Strategy usa **composição** e troca o algoritmo **inteiro**, inclusive em tempo de execução.

**"Isso não é o Adapter?"**
Não. O **Adapter** faz uma coisa **incompatível** funcionar (tipo adaptador de tomada de 3 pinos para 2). As pontas não convertem nada: são **maneiras diferentes de fazer a mesma tarefa**, todas já feitas para aquele encaixe.

**"E para o Decorator?"**
O Decorator **acrescenta camadas por fora** de algo que já existe (o açaí ganha granola por cima e continua açaí). O Strategy **troca o miolo**: só uma ponta encaixada por vez.

**"Por que não usar herança?"**
Por causa das 40 chaves: uma classe para cada variação, código repetido (o cabo) e, para trocar de comportamento, tem que trocar o objeto inteiro.

**"Quem escolhe a estratégia?"**
O **cliente** (o código que usa o contexto) — na história, o Seu Valdir olhando o parafuso. O contexto (a parafusadeira) só recebe a ponta e usa.

**"Quando tu NÃO usaria?"**
Quando são poucos comportamentos fixos que não vão mudar. Se ele só trabalhasse com parafuso de fenda, a parafusadeira com estojo seria exagero.

**"A parafusadeira precisa saber qual ponta está usando?"**
Não, e esse é o ponto. Ela só conhece "a base sextavada" (a interface). Qualquer ponta que respeite a base funciona.
