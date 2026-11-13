# Fios e junções

A ligação de cada rede é um **grafo de segmentos ortogonais** (`bw_core::wiring`), não uma lista de fios ponto-a-ponto.

## Conceitos

| Termo | Significado |
|---|---|
| **Nó** (`NodeId`) | Um pino de componente, uma **junção** (ponto de solda) ou um **vértice de curva**. Um pino tem no máximo um nó, sempre em cima do pino. |
| **Segmento** (`SegmentId`) | Linha horizontal ou vertical entre dois nós. Só as **pontas** ligam: dois fios que se cruzam ou sobrepõem sem partilhar um nó **não** estão ligados (como num esquema). |
| **Junção** | Onde se encontram três ou mais segmentos (um nó solto com 3+, ou um pino com 2+, porque o *stub* do pino conta). O ponto é desenhado automaticamente. |
| **Rede** | Componente ligada do grafo. |

Regra elétrica de cada rede: **no máximo um condutor normal**, ou **só condutores tri-state**. Nunca duas saídas normais juntas.

## Desenhar fios (ferramenta Wire)

1. Clique num pino ou num fio existente para começar (num fio, o ponto mais próximo da grelha passa a ser uma junção).
2. O troço até ao cursor é um L; `/` ou `Espaço` troca o lado da curva (horizontal ou vertical primeiro).
3. Clicar no vazio fixa uma curva.
4. Clicar num pino, numa junção/curva ou num fio termina (num fio, cria uma junção).
5. `Del`/`Backspace` tira a última curva; `Esc` cancela.

Ligar duas saídas normais à mesma rede é recusado com uma mensagem na barra de estado, por exemplo: *"cannot join two outputs on one net (component #a pin x and component #b pin y): only tri-state outputs may share a net"*.

## Editar fios (ferramenta Select)

- **Clicar** num fio seleciona o segmento; as propriedades mostram quem conduz a rede.
- **Arrastar uma junção ou curva** move-a.
- **Arrastar um segmento** desloca-o na perpendicular: as pontas que podem acompanhar (curvas cujos outros segmentos são perpendiculares) deslizam; as outras (pinos, junções) ficam e ganham um segmento de ligação.
- **Mover, rodar ou mudar o tipo** de um componente faz *rubber-banding*: cada segmento ligado a um pino que deixaria de ser ortogonal faz deslizar a curva da outra ponta ou ganha um canto novo (um L). Os fios continuam ligados aos mesmos pinos.
- `Del` apaga o segmento; o que fica pendurado é limpo e as curvas alinhadas fundem-se. Pode partir uma rede em duas.
- Passar o rato sobre um fio **realça a rede inteira**.

## Edições do modelo

Todas as alterações passam por `Edit` / `Circuit::apply`, que **valida tudo antes de mudar alguma coisa** (se falhar, o circuito fica igual):

| Edição | Efeito |
|---|---|
| `AddWire { from, to, via }` | As pontas são um pino, um nó existente ou um ponto no meio de um segmento (`WireEnd::OnSegment`, que é dividido e ganha uma junção). `via` são as curvas; dois pontos não alinhados ganham um canto (horizontal primeiro). |
| `RemoveSegment` | Apaga um segmento e limpa o que fica pendurado. |
| `MoveNode` | Move uma junção ou curva (os pinos não se movem sozinhos). |
| `DragSegment(s, d)` | Desloca um segmento na perpendicular. |

## Normalização

Depois de cada edição, só à volta do que mudou:

- pontas soltas são apagadas (até ao pino ou à junção seguinte);
- uma curva cujos dois segmentos ficaram alinhados desaparece (os segmentos fundem-se);
- segmentos de comprimento zero juntam os dois nós (dois pinos nunca se fundem);
- segmentos duplicados entre os mesmos dois nós são removidos.

Cada edição trabalha só sobre a adjacência dos nós tocados; juntar redes percorre só as redes envolvidas. Nada é O(total de fios): apagar um componente com 100k componentes no circuito custa ≈0,003 ms. Os nós guardam até quatro segmentos sem alocar memória.

## Tri-state e barramentos

- Só saídas tri-state (os *buffers* tri-state, as saídas de dados das memórias e as saídas tri-state de macros) podem partilhar uma rede.
- Um barramento desenha-se como uma linha com junções: cada saída tri-state e cada entrada liga-se a ela.
- O simulador resolve a rede sempre que um condutor muda: nenhum ativo → Z; exatamente um → o valor dele; mais de um → X.
- Se, **depois de o circuito estabilizar**, dois ou mais condutores estão a conduzir 0/1, há ***bus contention*** e a simulação para. Ver [[Simulação|Simulacao]].

## Cores

| Nível | Cor do fio |
|---|---|
| 0 | verde escuro |
| 1 | verde claro |
| Z (flutuante, sem condutor) | cinzento-azulado |
| X (desconhecido/conflito) | laranja |

A cor de cada segmento e de cada ponto de junção é a do condutor da rede (o menor pino de saída, para ser determinístico). Num barramento, todos os segmentos mostram o nível resolvido. O ponto de junção tem 0,46 unidades de diâmetro e não é desenhado com zoom muito afastado.

## Limitações

- Mover um componente, junção ou segmento para cima de outro fio **não** os liga nem os separa: as ligações só mudam ao desenhar ou apagar.
- Arrastar aplica-se ao largar; a pré-visualização é um esboço do L e o resultado final é o do modelo.
- Mover uma curva ou junção para cima de outra do mesmo segmento funde-as.
- Os *stubs* dos pinos de **entrada** têm a cor do contorno do componente e não a do fio (o fio que chega ao pino tem a cor certa).
- O realce da rede desenha no máximo 4000 segmentos visíveis por frame.
