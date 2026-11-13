# Limitações e roadmap

O bitwerk está **em desenvolvimento** (versão `0.1.0`). Esta página reúne as limitações conhecidas e o que ainda falta em relação ao Digital Works.

## Limitações conhecidas

### Edição

- **Não há desfazer/refazer nem copiar/colar.**
- A seleção múltipla serve para criar macros e apagar; arrastar move só o componente agarrado.
- Fios: só as pontas ligam. Mover algo para cima de outro fio não liga nem separa nada; as ligações só mudam ao desenhar ou apagar. Mover uma curva ou junção para cima de outra do mesmo segmento funde-as.
- Mudar parâmetros que alteram os pinos (por exemplo o tamanho de uma memória) só é possível sem fios ligados.
- O conteúdo das memórias só se edita no nível raiz.

### Interface e desenho

- A escolha **ANSI/IEC não é gravada** entre sessões (a persistência do eframe não está ativa).
- O ajuste automático da vista (*fit to view*) ainda não é ideal: em alguns casos o circuito fica pequeno no ecrã.
- Os ***stubs* dos pinos de entrada não têm a cor do nível**: usam a cor do contorno do componente, porque a instância só aponta para os sinais das suas saídas (o fio que chega ao pino tem a cor certa).
- Os rótulos dos símbolos e os nomes das macros aparecem em maiúsculas (as anotações têm minúsculas).
- O realce da rede desenha no máximo 4000 segmentos visíveis por frame.
- A pré-visualização do Parts Centre não mostra o estilo IEC.
- O menu nativo só existe em macOS.

### Simulação e componentes

- **Não há pinos bidirecionais.** A RAM tem dados de entrada (D) e de saída (Q) separados; um barramento conduzido dos dois lados não pode atravessar a fronteira de uma macro. Na importação do Digital Works, o interruptor de dois terminais e as *tags* bidirecionais são **aproximados** (ver [[Importação do Digital Works|Importacao-do-Digital-Works]]).
- A RAM é assíncrona e escreve por nível; não há variante síncrona nem pino OE separado.
- Gravar o projeto guarda o conteúdo de projeto das memórias, não o que a RAM escreveu durante a simulação (Stop também o repõe).
- Um JK em modo *latch* não existe (oscilaria). Um flip-flop com o relógio flutuante nunca dispara.
- A vista interior de uma macro mostra o estado de uma instância, mas clicar num interruptor lá dentro muda a definição (todas as instâncias). Uma definição aberta sem instância não mostra estado.
- O simulador recompila a *netlist* inteira a cada lote de edições (≈20–30 ms para 100k componentes, em fundo).

### Digital Works

- **A velocidade do relógio não está no ficheiro** `.dwm`: os relógios e geradores importados assumem **1 Hz** (10 *ticks* por meio período a 20 *ticks*/s).
- Não são importados: a marcação da janela *Logic History*, desenhos livres, ícones desenhados das macros e cores dos fios.
- **A exportação para `.dwm` nunca foi testada no Digital Works real**: a confiança vem da ida e volta com o importador, do *parser* Python e da comparação estrutural com os ficheiros reais. O maior risco são as **saídas numéricas** (o formato de apresentação não existe no ficheiro).
- A exportação perde informação: modo de simulação e nível X, velocidade dos relógios, formato das saídas numéricas, botões de pressão (passam a interruptores), nomes dos pinos das macros, texto do *datasheet*, rotação dos símbolos que o próprio Digital Works desenha; texto com várias linhas é dividido; carateres fora do Windows-1252 passam a `?`. Portas largas e variantes de flip-flops que o Digital Works não tem são reconstruídas com portas auxiliares (mesmo comportamento). Ver [[Exportação para o Digital Works|Exportacao-para-o-Digital-Works]].
- O Digital Works copia as macros para cada instância: hierarquias grandes dão ficheiros grandes e acima de 2 milhões de objetos a exportação é recusada.

### Desempenho

- Ainda não há um LOD agregado para zoom muito afastado (com tudo visível, a GPU desenha cada instância).
- Editar dentro de uma macro clona o corpo da definição a cada edição (um corpo com dezenas de milhares de componentes tornaria cada edição lenta).
- O *sweep* com janela ainda não foi repetido de forma válida depois da última mudança de renderização. Ver [[Desempenho]].

### Qualidade

- O `cargo deny check` (`make audit`) ainda não foi corrido. Ver [[Segurança|Seguranca]].
- O alvo de *fuzzing* `roundtrip_dwm` (exportação) só foi compilado; ainda não correu numa sessão de *fuzzing*.

## Funcionalidades do Digital Works ainda não implementadas

| Funcionalidade | Estado |
|---|---|
| Janela **Logic History** (diagrama temporal) | Não implementada |
| **Template Editor** (desenho de ícones de macros) | Não implementado; as macros usam caixa ou DIL |
| **Impressão** | Não implementada |
| Pinos / contactos bidirecionais | Não existem; aproximados na importação (e, na exportação, a RAM usa *buffers* tri-state) |
| Velocidade de relógio global | Usa-se o ritmo de *ticks*/s da barra; não é lida dos ficheiros |

## Roadmap (pendente)

Itens que decorrem das limitações acima; não há datas nem ordem definida:

- Desfazer/refazer e copiar/colar.
- Persistência de preferências (estilo de símbolos e outras).
- Logic History, editor de *templates*/ícones e impressão.
- Melhor ajuste da vista e cor dos *stubs* de entrada.
- LOD agregado para zoom muito afastado.
- Correr `cargo deny check` e repetir o *sweep* com janela.
- Abrir ficheiros exportados no Digital Works real (em especial saídas numéricas) e correr o *fuzzing* do `roundtrip_dwm`.
