# Implementação em Hardware de um Acelerador com Arranjo Sistólico para Multiplicação de Matrizes de Ordem N


## Diagrama Systolic Core


<p align="center">
<img title="Arquitetura Systolic Core" alt="Alt text" src="images/ArquiteturaSystolicCoreBlueDataShifit.png" width="100%" height="100%">
</p>

## Execução em Hardware(FPGA) vs Simulação


## Arquitetura em Pipeline do Systolic Core
<p align="center">
<img title="Custo Amortizadoda Multiplicação de Matrizes overhead fixo diluido pelo lote @300MHz Systolic - 16x16-8 Bits" alt="Alt text" src="images/CustoAmortizadodaMultiplicacaodeMatrizes_ overheadfixodiluidopelolote@300MHzSystolic-16x16.png" width="100%" height="100%">
</p>

<p align="center">
<img title="Arquitetura Systolic Core" alt="Alt text" src="images/DataFlowArchitecturePipelineforGEMM.png" width="100%" height="100%">
</p>


## Medições de Tempo -  Simulação VS Real

<p align="center">
<img title="Arquitetura Systolic Core" alt="Alt text" src="images/ZynqZCU106 (7).png" width="75%" height="75%">
</p>


## Ciclos em Escala Real
<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/full_scale_cycles.png" width="100%" height="100%">
</p>

## Ciclos em Escala Real com o Novo Fluxo de Dados
<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/full_scale_cycles_fluxo_novo.png" width="100%" height="100%">
</p>


## Comparação de Quantidade de Ciclos no Testbench

<p align="center">
  <img
    title="Arquitetura Systolic Core – simulação e FPGA sem FIFO"
    alt="Arquitetura Systolic Core – simulação e FPGA sem FIFO"
    src="images/Analysis/Testbench – Versão Base (Ciclos_Clock).png"
    width="30%"
  />
  <img
    title="Arquitetura Systolic Core – FPGA com FIFO"
    alt="Arquitetura Systolic Core – FPGA com FIFO"
    src="images/Analysis/Testbench – Versão 1 Otimizada  (Ciclos_Clock).png"
    width="30%"
  />
  <img
    title="Arquitetura Systolic Core – FPGA com FIFO"
    alt="Arquitetura Systolic Core – FPGA com FIFO"
    src="images/Analysis/Testbench – Versão 2 Otimizada  (Ciclos_Clock).png"
    width="30%"
  />
    &nbsp;&nbsp;&nbsp;
</p>

## Comparação de Quantidade de Ciclos na FPGA
<p align="center">
  <img
    title="Arquitetura Systolic Core – simulação e FPGA sem FIFO"
    alt="Arquitetura Systolic Core – simulação e FPGA sem FIFO"
    src="images/Analysis/FPGA – Versão Base (Ciclos_Clock).png"
    width="30%"
  />
  <img
    title="Arquitetura Systolic Core – FPGA com FIFO"
    alt="Arquitetura Systolic Core – FPGA com FIFO"
    src="images/Analysis/FPGA – Versão 1 Otimizada (Ciclos_Clock).png"
    width="30%"
  />
  <img
    title="Arquitetura Systolic Core – FPGA com FIFO"
    alt="Arquitetura Systolic Core – FPGA com FIFO"
    src="images/Analysis/FPGA – Versão 2 Otimizada(Ciclos_Clock).png"
    width="30%"
  />
    &nbsp;&nbsp;&nbsp;
</p>



##  Estimativa de Potência


<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/Analysis/Power estimated for Programmable Logic (PL) vs Systolic Array Size @ 200 MHz.png" width="100%" height="100%">
</p>

##  Porcentagem de Utilização da FPGA Zynq UltraScale+ (ZCU106)

<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/Analysis/CLB LUTs vs Systolic Arrays Size @ 200 MHz.png" width="100%" height="100%">
</p>


##  Porcentagem de Utilização da FPGA Zynq UltraScale+ (ZCU106) Logarítmica

<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/Analysis/Log CLB LUTs vs Systolic Arrays Size @ 200MHz.png" width="100%" height="100%">
</p>

##  Análise de Tempo

<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/Analysis//Hold vs Systolic Array Size @ 200 MHz.png" width="100%" height="100%">
</p>


<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/Analysis//Hold vs Systolic Array Size @ 200 MHz.png" width="100%" height="100%">
</p>
<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/Analysis/Setup  Slack vs Systolic Array Size @ 200 MHz.png" width="100%" height="100%">
</p>

##  Diagrama do Estruturador Temporal de Fluxo de Dados

<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/EstruturadorTemporalDeFluxoDeDados.png" width="50%" height="50%">
</p>


## Vivado Diagrama
<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/zynq_dma.png" width="100%" height="100%">
</p>

## Vivado Diagrama
<p align="center">
<img title="Diagrama Zynq+ Systolic Core" alt="Alt text" src="images/systolic_wrapper.png" width="100%" height="100%">
</p>


## Objetivos

A multiplicação de matrizes é uma operação muito comum em problemas científicos e de engenharia. A implementação sequencial dessa operação consome muito tempo para matrizes grandes; a solução de força bruta resulta em um tempo computacional O(n^3) , para matrizes nxn.


## Introdução 

Computadores paralelos bidimensionais conectados em malha são frequentemente utilizados em configuração de matriz sistólica para a multiplicação de matrizes. Para simplificar, assumimos matrizes de entrada de tamanho 4 x 4 contendo elementos inteiros de um bit. A Figura 3.1 mostra as operações a serem realizadas. Os símbolos ● e + representam as operações inteiras de multiplicação e adição, respectivamente.

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/RefFig1.png" width="90%" height="90%">
</p>

As duas matrizes A e B são deslocadas para os processadores de contorno na coluna 1 e linha 1, respectivamente, conforme mostrado na Figura. Os 0s à esquerda e à direita nas linhas e colunas são empregados para que os elementos air e Brj cheguem ao núcleo Pij simultaneamente para que a operação Air ● Brj seja executada. Cij é inicializado como 0 em Pij , para todos os i, j = 1, 2, 3, 4. No final, o núcleo Pij conterá cij , para 1 ≤ i, j ≤ 4

Sempre que um processador Pij recebe duas entradas b e a do norte e do oeste, respectivamente, ele executa o seguinte conjunto de operações, nesta ordem:

ele calcula a ● b ;
ele adiciona o resultado ao valor anterior Cij e armazena o resultado em Cij ;
ele envia a para Pi,j+1 , a menos que j = 4 ; e
ele envia   b para Pi+1, j , a menos que i = 4 .
Este algoritmo leva tempo O(n) , para   matrizes n xn .

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/RefFig2.png" width="90%" height="90%">
</p>

## SystolicArrayImplementation

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/SystolicArrayImplementation.png" width="90%" height="90%">
</p>

## Estrutura de Diretórios
```
.
├── Makefile
├── README.md
├── images
│   ├── RefFig1.png
│   ├── RefFig2.png
│   ├── SystolicMatrixMultply.png
│   ├── accumulator.png
│   ├── accumulator_nivel_rtl.png
│   ├── shiftmatrix.png
│   ├── testMatrix5x5wolframAlpha.png
│   └── testeMatrix5x5.png
├── rtl
│   ├── ShiftMatrix.sv
│   ├── accumulator.sv
│   └── systolicMatrixMultiply.sv
└── tb
    └── tb.sv

4 directories, 14 files
```

## Descrição do Bloco ShiftMatrix
Este módulo estrutura as matrizes de acordo com a topologia do acelerador.


``Exemplo:``

$$
M = \begin{pmatrix}
A_{00} & A_{01} & A_{02} \\
A_{10} & A_{11} & A_{12} \\
A_{20} & A_{21} & A_{22} \\
\end{pmatrix}
$$

`` A saída será as colunas de: ``

$$
M = \begin{pmatrix}
   & 0 & 0 & A_{00} & A_{01} & A_{02} \\
   & 0 & A_{10} & A_{11} & A_{12} & 0 \\
   & A_{20} & A_{21} & A_{22}& 0 & 0 \\
\end{pmatrix}
$$
## Interface de Conexão do ShiftMatrix

```verilog

module shiftMatrix#(parameter WIDTH, SIZE)(
    input  logic rst_n_async                                 , 
    input  logic clock                                  ,
    input  logic [WIDTH-1:0] Min[SIZE-1:0][SIZE-1:0]    ,
    output logic [SIZE*WIDTH-1:0] shiftMatrixOut 
);

WIDTH: Quantidade de bits de cada elemento da matriz
SIZE : Dimensão da matriz

Entradas:
    clock
    rst_n_async -> Reset síncrono
    Min    -> Matriz de Entrada
Sáida 
    ShiftMatrixOut -> Matriz de sáida da forma Coluna_j de M

````

## Símbolo do Bloco ShiftMatrix

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/shiftmatrix.png" width="90%" height="90%">
</p>


## Descrição do Bloco Accumulator

Este módulo é a núcleo do acelerador. Composto por um somador e um multiplicador responsável por acumular o produto das linhas/colunas da multiplicação das matrizes


## Interface de Conexão do Accumulator

```verilog

module accumulator_cells#(
    parameter WIDTH = 16
)(

    input  logic             clock   ,
    input  logic             rst_n_async  ,
    input  logic [WIDTH-1:0] a       ,
    input  logic [WIDTH-1:0] b       ,
    output logic [WIDTH-1:0] x       ,
    output logic [WIDTH-1:0] y       ,
    output logic [WIDTH-1:0] z       
);

WIDTH: Quantidade de bits do acumulador
Entradas:
    clock
    rst_n_async -> Reset síncrono
    a      -> operando 1
    b      -> operando 2
Sáida 
    z       -> Resultado do produto das Linhas
    x       -> Pipeline do operando a
    y       -> Pipeline do operando b
````

## Símbolo do Bloco Accumulator

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/accumulator.png" width="90%" height="90%">
</p>

## Visão Interna do Bloco

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/accumulator_nivel_rtl.png" width="90%" height="90%">
</p>


## Descrição do Bloco SystolicMatrixMultiply

Este módulo é o Acelerador de multiplicação de matrizes.

## Interface de Conexão do  SystolicMatrixMultiply

```verilog

module systolicMatrixMultiply#(
    parameter WIDTH = 16, SIZE=3, WIDTHx = 4
)(
    input  logic                  clock                                  ,
    input  logic                  rst_n_async                                 ,
    input  logic [WIDTHx-1:0]     a_input [SIZE-1:0][SIZE-1:0]           ,
    input  logic [WIDTHx-1:0]     b_input [SIZE-1:0][SIZE-1:0]           ,
    output logic [WIDTH-1:0]      output_produc_a_b [SIZE-1:0][SIZE-1:0]
);
WIDTHx: Quantidade de bits de cada elemento da matriz
WIDTH : Quantidade de bits do acumulador
SIZE  : Dimensão da matriz

Entradas:
    clock
    rst_n_async  -> Reset síncrono
    a_input -> Operando 1
    b_input -> Operando 2
Sáida 
    output_produc_a_b -> Resultado
````

## Símbolo do Bloco SystolicMatrixMultiply

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/SystolicMatrixMultply.png" width="90%" height="90%">
</p>

## Teste Funcional de uma multiplicação Matricial de Ordem 5

Dada a matriz:

$$ M = \begin{pmatrix}
& 1 & 2 & 3 & 4 & 5 \\
& 6 & 7 & 8 & 9 & 10 \\
& 11 & 12 & 13 & 14 & 15 \\
& 16 & 17 & 18 & 19 & 20 \\
& 21 & 22 & 23 & 24 & 25 \\
\end{pmatrix}\ $$

$$Calcule: M^2 $$

<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/testMatrix5x5wolframAlpha.png" width="90%" height="90%">
</p>


<p align="center">
<img title="Entrada da Rede" alt="Alt text" src="images/testeMatrix5x5.png" width="90%" height="90%">
</p>




## Referências
[Systolic-Array Implementation of Matrix-By-Matrix Multiplication](https://ecelabs.njit.edu/ece459/lab3.php).
