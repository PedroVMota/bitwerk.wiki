# bitwerk

**bitwerk** é um simulador de circuitos lógicos digitais para **macOS**, escrito em **Rust**, com renderização na GPU (wgpu sobre Metal). É inspirado nas ferramentas educativas clássicas de lógica digital — em particular no **Digital Works 3.0.5** (Win32) —, mas o código, os símbolos e o formato de ficheiro são próprios. Consegue ainda **importar** circuitos, macros e mapas de memória do Digital Works.

> **Estado:** em desenvolvimento (versão `0.1.0`). Ainda não há desfazer/refazer nem copiar/colar. Ver [[Limitações e roadmap|Limitacoes-e-Roadmap]].

## O que já faz

| Área | Resumo |
|---|---|
| Componentes | Portas AND/OR/NAND/NOR/XOR/XNOR (2 a 8 entradas), NOT, *buffer* tri-state, flip-flops D/RS/JK (4 modos de disparo, PRE/CLR assíncronos), RAM/ROM, interruptores, botões de pressão, entradas de impulsos, relógios, geradores de sequências, VCC/massa, LEDs, mostradores de 7 segmentos, saídas numéricas e anotações de texto. Ver [[Componentes]]. |
| Fios | Grafo de segmentos ortogonais com junções automáticas, *rubber-banding* e barramentos tri-state. Ver [Fios e junções](Fios-e-Juncoes). |
| Simulação | Orientada a eventos, lógica de quatro estados (0, 1, Z, X), dois modos de avaliação (atraso unitário e sequencial compatível com o Digital Works), deteção de *race conditions* e de *bus contention*. Ver [Simulação](Simulacao). |
| Memória | RAM/ROM até 16 384 palavras de 16 bits, janela de conteúdo com edição ao vivo, ficheiros `.map`. Ver [Memória](Memoria). |
| Macros | Sub-circuitos hierárquicos **referenciados** (não copiados), navegação para dentro de uma instância com o estado ao vivo, modelos em caixa ou DIL, *datasheets*. Ver [Macros e hierarquia](Macros-e-Hierarquia) e [Parts Centre](Parts-Centre). |
| Importação | Ficheiros `.dwm`, `.dwt` e `.map` do Digital Works, com relatório detalhado. Os 495 `.dwm` do pacote oficial importam sem erros. Ver [Importação do Digital Works](Importacao-do-Digital-Works). |
| Desempenho | Testado com 100 mil componentes (≈778 mil instâncias na GPU) e com 37 500 instâncias de macros, sem engasgos. Ver [[Desempenho]]. |
| Segurança | Sem `unsafe`, sem rede, todos os ficheiros tratados como entrada hostil, *fuzzing*. Ver [Segurança](Seguranca). |

## Prioridades do projeto

1. **Desempenho** — a interface nunca pode engasgar ao fazer zoom, *pan* ou ao manipular muitos objetos, e a simulação nunca bloqueia a interface.
2. **Segurança do código** — não há `unsafe`, todos os ficheiros são tratados como entrada hostil, não há rede e nada de um ficheiro é executado.

## Por onde começar

- [[Instalação e compilação|Instalacao-e-Compilacao]] — requisitos, `make`, *bundle* `.app`.
- [[Guia rápido|Guia-Rapido]] — o primeiro circuito em poucos minutos.
- [[Interface]] — ferramentas, paleta, propriedades, menus e atalhos.
- [[Linha de comandos|Linha-de-Comandos]] — opções do executável `bitwerk`.

## Para quem desenvolve

- [[Arquitetura]] — *crates*, *threads*, fluxo de dados UI ↔ simulador, *pipeline* de renderização.
- [[Formato de ficheiros|Formato-de-Ficheiros]] — `.bitwerk` (RON v5), `.bwmacro`, `.map`.
- [[Testes e qualidade|Testes-e-Qualidade]] e [[Contribuir]].

## Histórico

| *Commit* | Conteúdo |
|---|---|
| `c976416` | Versão inicial: portas, interruptores, relógios, LEDs, renderizador wgpu e motor de simulação. |
| `d52fe3b` | Flip-flops, tri-state, memória, sinais de quatro estados e junções de fios. |
| `68ee031` | Macros, navegação na hierarquia e Parts Centre. |
| `c4c7cde` | Importação de circuitos, macros e mapas de memória do Digital Works (`.dwm`). |
| `7917cd3` | Seta ASCII no relatório de importação (a fonte da UI não tem U+2192). |
