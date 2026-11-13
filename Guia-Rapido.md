# Guia rápido

Este guia constrói um **meio somador** (XOR + AND) e põe-no a simular. Demora poucos minutos.

## 1. Abrir a aplicação

```sh
make run
```

A janela tem a **paleta** à esquerda, o ***canvas*** ao centro, as **propriedades** à direita e a **barra** com Run/Stop/Pause/Step em cima. Ver [[Interface]].

## 2. Colocar os componentes

1. Na paleta, em **Inputs**, escolha o **interruptor** (*Toggle*) e clique duas vezes no *canvas* para pôr dois interruptores (A e B), um por cima do outro.
2. Em **Gates**, confirme que *Gate inputs* está a 2, escolha **XOR** e clique à direita dos interruptores. Faça o mesmo com **AND**, por baixo.
3. Em **Outputs**, escolha o **LED** e ponha um à direita de cada porta.

Enquanto escolhe o sítio, o símbolo aparece em transparência. Tudo encaixa na grelha. Para rodar o componente selecionado, prima `R`.

## 3. Ligar os fios

1. Escolha a ferramenta **Wire**.
2. Clique no pino de saída do interruptor A e depois no pino de entrada de cima do XOR. O troço é um L; `/` ou `Espaço` troca o lado da curva.
3. Para levar A também ao AND, comece um fio **em cima do fio existente**: o ponto mais próximo da grelha passa a ser uma **junção** (ponto de solda), desenhada automaticamente. Termine na entrada de cima do AND.
4. Repita para B (entradas de baixo) e ligue cada saída ao seu LED.

Clicar no vazio fixa uma curva; `Del`/`Backspace` tira a última curva e `Esc` cancela. Dois fios que se cruzam **sem** partilhar um nó não estão ligados, como num esquema. Ver [[Fios e junções|Fios-e-Juncoes]].

## 4. Simular

- Prima **Run** (F9). O estado passa a *Running* e o contador de *ticks* avança.
- Escolha a ferramenta **Interact** e clique nos interruptores. Os LEDs mostram a soma (XOR) e o transporte (AND).

Mesmo com a simulação parada, a parte combinacional é reavaliada depois de cada edição e os interruptores respondem à ferramenta Interact; o tempo (relógios) só avança com Run ou Step.

Cores dos fios: verde escuro = 0, verde claro = 1, cinzento-azulado = Z (flutuante), laranja = X (desconhecido/conflito). Ver [[Simulação|Simulacao]].

## 5. Gravar

*File → Save* (⌘S) grava um ficheiro `.bitwerk` (texto RON). *File → Open…* (⌘O) abre-o. Ver [[Formato de ficheiros|Formato-de-Ficheiros]].

## Próximos passos

- Abra os exemplos incluídos em `examples/`:

  | Ficheiro | Conteúdo |
  |---|---|
  | `half-adder.bitwerk` | O circuito deste guia (cada entrada chega às duas portas por uma junção). |
  | `all-components.bitwerk` | Tipos combinacionais, vários números de entradas e rotações. Experimente com `--style iec`. |
  | `flipflops-memory.bitwerk` | Contador síncrono de 4 bits com JK master-slave, barramento tri-state e uma RAM 16 × 4 endereçada pelo contador. `--run` põe-no a contar; `--memory-window 18` abre a memória. |
  | `bus-contention.bitwerk` | Dois tri-state ativos na mesma rede: a simulação para logo com *bus contention*. |
  | `macros-demo.bitwerk` | Contador de décadas → *driver* BCD → 7 segmentos, um somador de 4 bits e uma NAND quádrupla em DIL-14. `--enter 3` abre o contador a correr. |

  ```sh
  ./target/release/bitwerk examples/flipflops-memory.bitwerk --run
  ```

- Agrupe componentes numa macro: [[Macros e hierarquia|Macros-e-Hierarquia]].
- Coloque peças prontas: [[Parts Centre|Parts-Centre]].
- Abra um circuito antigo do Digital Works: [[Importação do Digital Works|Importacao-do-Digital-Works]].
