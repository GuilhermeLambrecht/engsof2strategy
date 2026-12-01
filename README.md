# O Seu Valdir e a parafusadeira — padrão Strategy

| | |
|---|---|
| **Disciplina** | Engenharia de Software II — Faculdades Senac RS |
| **Padrão** | Strategy (GoF) |
| **Categoria** | Comportamental |
| **Integrante** | Guilherme Lambrecht |
| **Slides** | [`slides/strategy-parafusadeira.pdf`](slides/strategy-parafusadeira.pdf) |

---

## 1. A história

O Seu Valdir trabalha de marido de aluguel. Ele vai na casa das pessoas montar móvel, instalar prateleira, trocar tomada. Quando começou, quase todo parafuso era de fenda, aquele de tracinho reto, e uma chave de fenda resolvia tudo.

Só que o mundo mudou. Móvel de loja passou a vir com parafuso Allen (sextavado). Eletrônico, com parafuso estrela. Tomada, com parafuso em cruz (Phillips). E cada tipo em vários tamanhos. Cada serviço pedia uma ferramenta diferente.

A primeira solução dele foi comprar uma chave para cada tipo e cada tamanho: quarenta chaves. Só que cada chave tinha o seu próprio cabo. Ele carregava quarenta cabos iguais só porque a pontinha mudava. A maleta pesava quinze quilos, e se esquecesse a chave certa em casa, o serviço parava.

Então ele tentou o contrário: comprou uma ferramenta que fazia tudo, com todas as pontas embutidas, tipo um canivete gigante. Ficou pesada e desajeitada. Quando a ponta em cruz quebrou, a ferramenta inteira foi para o conserto e ele ficou sem nenhuma. E quando apareceu um parafuso de um tipo que ela não tinha, a única saída era comprar outra ferramenta inteira.

Até que ele descobriu a parafusadeira com pontas. Uma ferramenta só, com motor, cabo e bateria, e um estojinho de pontas pequenas: fenda, cruz, Allen, estrela, em vários tamanhos. O segredo é que todas as pontas têm a mesma base sextavada e encaixam no mesmo lugar. A parafusadeira nem sabe que parafuso é aquele: ela só gira. Quem sabe lidar com o parafuso é a ponta.

Montando um guarda-roupa, as portas eram com parafuso em cruz e as dobradiças eram Allen. Ele tirava uma ponta e colocava a outra em dois segundos, sem largar a ferramenta e sem parar o serviço. E quando apareceu um tipo de parafuso que ele nunca tinha visto, ele comprou uma pontinha de cinco reais com a mesma base. A parafusadeira continuou igual, e as outras pontas também.

O que o Seu Valdir descobriu é o padrão de projeto **Strategy**.

### Os 6 momentos da narrativa

| Momento | O que acontece na história | Slides |
|---|---|---|
| 1. Personagem e cenário | Seu Valdir, marido de aluguel; no começo só existia parafuso de fenda | 1–2 |
| 2. O problema | Os parafusos viram vários tipos e tamanhos, e cada serviço pede uma ferramenta | 3 |
| 3. A tentativa ingênua | Primeiro 40 chaves, cada uma com seu cabo; depois um canivete que faz tudo | 4–5 |
| 4. A virada | Parafusadeira + pontas com a mesma base; troca no meio do serviço; ponta nova sem mudar nada | 6–9 |
| 5. A revelação | O nome do padrão e a ligação de cada elemento | 10 |
| 6. A moral | Onde aparece em software, quando usar e quando atrapalha | 11–12 |

---

## 2. Tabela de ligação: história ↔ padrão

| Na história | No padrão |
|---|---|
| A **parafusadeira**, que só sabe girar e não sabe o tipo do parafuso | **Contexto** (*Context*): faz a parte comum e delega o resto |
| A **base sextavada** que toda ponta tem | **Interface Strategy**: o contrato que toda estratégia cumpre |
| **Cada ponta** (fenda, cruz, Allen, estrela) | **Estratégias concretas** (*Concrete Strategies*) |
| A ponta que está encaixada agora | O Contexto guarda uma **referência** para a estratégia atual |
| A parafusadeira gira e a ponta faz o trabalho | O Contexto **delega** a execução para a estratégia |
| O **Seu Valdir** escolhendo a ponta conforme o parafuso | O **cliente** escolhe qual estratégia usar |
| Trocar a ponta no meio do guarda-roupa | Trocar a estratégia **em tempo de execução** |
| Ponta nova de R$ 5 sem mudar nada | Nova estratégia **sem alterar código existente** (princípio aberto/fechado) |
| As **40 chaves**, cada uma com o seu cabo | **Sem o padrão:** herança, uma subclasse por variação, código repetido, sem troca em tempo de execução |
| O **canivete** com tudo embutido | **Sem o padrão:** uma classe com `if/else` gigante |

---

## 3. Sem o padrão x com o padrão (no mesmo cenário)

O problema: existe **uma tarefa** (apertar um parafuso) com **várias maneiras** de ser feita, e essas maneiras crescem com o tempo.

### Sem o padrão, versão 1 — o canivete (`if/else`)

Uma classe só conhece todos os jeitos de parafusar.

```text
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

**Problemas:** a classe cresce para sempre; para acrescentar um tipo novo é preciso alterar código que já funcionava; mexer num `se` pode quebrar outro (a ponta quebrada leva a ferramenta inteira para o conserto); difícil de testar cada caso isolado.

### Sem o padrão, versão 2 — as 40 chaves (herança)

Uma subclasse para cada variação.

```text
class Chave { cabo; segurar(); parafusar(); }
class ChaveFenda   extends Chave { parafusar() {...} }
class ChaveCruz    extends Chave { parafusar() {...} }
class ChaveAllen   extends Chave { parafusar() {...} }
// ... uma classe para cada tipo e tamanho
```

**Problemas:** explosão de classes; a parte comum (o cabo) é repetida em todas; para trocar de comportamento é preciso trocar o objeto inteiro (largar uma chave e pegar outra).

### Com o padrão — a parafusadeira com pontas (Strategy)

A parte comum fica num objeto só (o contexto), e cada jeito de fazer vira uma peça separada que cumpre o mesmo contrato.

```text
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

// cliente (o Seu Valdir) montando o guarda-roupa
parafusadeira.trocarPonta(new PontaCruz())
parafusadeira.parafusar(portaDoGuardaRoupa)
parafusadeira.trocarPonta(new PontaAllen())
parafusadeira.parafusar(dobradica)
```

**O que melhora:** a `Parafusadeira` não tem nenhum `if` e não conhece nenhuma ponta específica, só a interface; um tipo novo de parafuso vira uma classe nova (`PontaTriangular implements Ponta`) sem mexer em nada que já existe; a ponta é trocada com o programa rodando.

---

## 4. Onde aparece em software de verdade

- **Formas de pagamento num checkout:** o carrinho é a parafusadeira; cartão, Pix e boleto são as pontas, e todos cumprem o mesmo contrato, "pagar este valor".
- **`Comparator` no Java:** em `lista.sort(comparador)`, o algoritmo de ordenação é sempre o mesmo e o critério de comparação (por nome, por preço) é a ponta trocável.
- **Cálculo de frete:** cada transportadora tem sua regra, todas atrás do mesmo contrato "calcular frete".
- **Autenticação:** a biblioteca Passport.js (Node) chama cada forma de login literalmente de *strategy* (senha, Google, GitHub).
- **Exportação/compactação de arquivos:** salvar em ZIP, PDF, PNG etc. pelo mesmo ponto de chamada.
- **O estacionamento da aula:** é o mesmo problema da história.

| Estacionamento (aula) | Parafusadeira (história) |
|---|---|
| `ContaEstacionamento` | Parafusadeira (contexto) |
| `CalculoValor` (interface) | Base sextavada |
| `CalculoDiaria`, `Calculo15Minutos` | Pontas |
| `valorConta(calculo)` → `calculo.calcular(...)` | Girar → a ponta trabalha |
| `if/else` com `instanceof` | Canivete |
| `ContaVeiculoHorista`, `ContaVeiculoDiarista`... | 40 chaves |

---

## 5. Pontos fortes e fracos

### Pontos fortes
- **Acaba com o `if/else` gigante:** cada jeito de fazer fica isolado na sua classe.
- **Aberto/fechado:** um jeito novo é uma classe nova, sem alterar as que já existem.
- **Troca em tempo de execução:** o comportamento muda com o programa rodando.
- **Testes mais fáceis:** cada estratégia pode ser testada sozinha.
- **Composição em vez de herança:** evita a explosão de subclasses e a repetição da parte comum.

### Pontos fracos / quando atrapalha
- **Exagero para poucos casos fixos:** com dois jeitos que nunca mudam, um `if` resolve e o padrão só cria classes a mais. Se o Seu Valdir só usasse parafuso de fenda, a parafusadeira com estojo seria exagero.
- **O cliente precisa conhecer as estratégias** para escolher a certa (o Seu Valdir precisa saber qual ponta usar em cada parafuso).
- **Todas precisam caber no mesmo contrato:** se uma estratégia precisa de dados que as outras não usam, a interface fica inchada ou recebe parâmetros inúteis.
- **Mais objetos e arquivos** para gerenciar.
- **Em linguagens com funções de primeira classe/lambdas**, muitas vezes basta passar uma função em vez de criar uma classe para cada estratégia.

---

## 6. Slides

Os slides seguem a regra da disciplina: no máximo uma palavra por slide, a palavra "Strategy" só no slide da revelação, e texto livre apenas nos créditos.

📄 [`slides/strategy-parafusadeira.pdf`](slides/strategy-parafusadeira.pdf)

| Slide | Momento | Palavra | Cena |
|---|---|---|---|
| 01 | Cenário | — | Seu Valdir com a maleta na porta de uma casa |
| 02 | Cenário | Fenda | Um parafuso de fenda e uma chave de fenda |
| 03 | Problema | — | Parafusos com cabeças diferentes |
| 04 | Tentativa ingênua | 40 | Maleta abarrotada de chaves |
| 05 | Tentativa ingênua | Tudo | Canivete gigante com uma ponta quebrada |
| 06 | Virada | Pontas | Parafusadeira e estojo de pontas |
| 07 | Virada | Encaixe | Close da base sextavada entrando na parafusadeira |
| 08 | Virada | Troca | Troca de ponta montando um guarda-roupa |
| 09 | Virada | Novo | Ponta nova chegando numa embalagem |
| 10 | Revelação | Strategy | Seu Valdir, parafusadeira e estojo em destaque |
| 11 | Moral | — | Ícones de pagamento e de ordenação encaixando no mesmo ponto |
| 12 | Moral | Quando? | Balança: parafusadeira com estojo x uma chave de fenda |
| 13 | Créditos | — | Nome do integrante e link do repositório |

---

## 7. Fontes das imagens

Todas as ilustrações dos slides foram **geradas por IA** a partir de prompts escritos para este trabalho (registrados em [`design.md`](design.md)). Nenhuma imagem foi retirada de banco de imagens ou de outro site.

| Slide(s) | Fonte | Data |
|---|---|---|
| 01 a 12 | Gerada por IA — Claude Design (Anthropic) | 30/11/2026 |
| 13 | Gerada por IA — Claude Design (Anthropic), ilustração do personagem; texto escrito pelo autor | 30/11/2026 |

---

## 8. Referências

- GAMMA, E.; HELM, R.; JOHNSON, R.; VLISSIDES, J. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
- GUERRA, E. *Design Patterns com Java: projeto orientado a objetos guiado por padrões*. Casa do Código.
- Refactoring Guru — Strategy: <https://refactoring.guru/pt-br/design-patterns/strategy> (usado só como referência do padrão; a analogia desta história é original).
- Material de aula de Engenharia de Software II — exemplo do estacionamento (`ContaEstacionamento` / `CalculoValor`).

## Outros arquivos do repositório

- [`historia.md`](historia.md) — roteiro de estudo slide a slide e perguntas prováveis.
- [`design.md`](design.md) — prompts e identidade visual usados para gerar os slides.
- [`CONTEXTO.md`](CONTEXTO.md) — contexto do trabalho para o agente de IA que ajudou na preparação.
