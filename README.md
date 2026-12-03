# processamento-sinais-I
Repositório contendo os códigos e arquivos utilizados nas aulas
práticas da disciplina de Processamento de Sinais I,
ministrada pelo Prof. Rafael S. Chaves.

## Conteúdo

- Aula 01 — Sinais e Sistemas (sinais cossenoidais, chirps, amostragem
  de áudio, convolução com resposta ao impulso)
- Aula 02 — Amostragem (análise espectral, subamostragem,
  sobreamostragem, amostragem na frequência de Nyquist e reconstrução)
- Aula 03 — Transformada z (resposta em frequência, diagrama de polos e zeros, 
  filtros de recuperação e aproximações FIR)
- Aula 04 — DFT e DCT (DTFT vs. DFT, resolução espectral e zero-padding,
  compressão de áudio por DFT/DCT, compressão de imagens por DCT em blocos)
- Aula 05 — DCT (compressão de áudio por DFT/DCT, energia de imagens na DCT 2-D,
  compressão de imagens por DCT em blocos)
- Aula 06 — Transformadas de Wavelets (transformada de Hadamard em CDMA, análise de sinal
  não estacionário com wavelets, remoção de ruído por limiarização)
- Aula 07 — Projeto de Filtros IIR (blocos de 2ª ordem, associações em cascata e em paralelo, 
  quantização de coeficientes, remoção de interferências em áudio)
- Aula 08 — Projeto de Filtros FIR (método das janelas com implementação própria, filtros a partir 
  de respostas de módulo dadas, remoção de interferências em áudio e comparação com os filtros IIR da Aula 07)


## Requisitos
Para executar os códigos, são necessários:

- Python 3.10+
- NumPy
- SciPy
- Matplotlib
- PyWavelets (transformadas de wavelets na Aula 06)
- Um ambiente com kernel Jupyter/IPython para abrir arquivos `.ipynb`
  (ex.: Jupyter Notebook/Lab, VS Code com a extensão Jupyter, Google
  Colab, Kaggle Notebooks, entre outros)
- IPython (para reprodução de áudio inline via `IPython.display.Audio`)

## Instalação

Clone o repositório: git clone [https://github.com/Isaq0711/processamento-sinais-I] 

Entre na pasta: cd processamento-sinais-I

Instale as dependências:pip install -r requirements.txt

## Como utilizar

Cada aula possui uma pasta própria. Por exemplo, para a Aula 01: 
cd aula-01

Antes de executar, disponibilize os arquivos de dados indicados na
seção da aula correspondente (abaixo) na subpasta `dados/`.

Abra o notebook no ambiente de sua preferência (Jupyter Notebook/Lab,
VS Code, Google Colab etc.). No Colab, ou em qualquer ambiente sem
acesso direto ao sistema de arquivos local, use o bloco de upload
comentado na célula de setup (`files.upload()`) para enviar os
arquivos de dados.


## Organização das pastas 
aula-0N/

codigo -> células/scripts da atividade

dados/ -> arquivos de entrada fornecidos pelo professor

resultados/ -> figuras/saídas geradas ao rodar o notebook


---

## Aula 01 — Sinais e Sistemas

Geração de sinais cossenoidais e chirps, leitura/reprodução de áudio
em diferentes frequências de amostragem, análise espectral (FFT) e
convolução com resposta ao impulso.

**Pasta:** `aula-01`

**Arquivos de dados necessários** (colocar em
`aula-01/dados/`):

- `handel.wav`
- `h_banheiro.wav`
- `sinal_taca.wav`

**Ordem de execução das células** (reaproveitam variáveis entre si):

1. **Setup** — importações e funções utilitárias (`gerar_cosseno`,
   `gerar_chirp`, `ler_wav`, `tocar`, `plotar_tempo`,
   `plotar_espectro`, `calcular_espectro`)
2. **Questão 1** — sinais cossenoidais (500, 5000, 10000 Hz)
3. **Questão 2** — chirps (linear, quadrático, logarítmico)
4. **Questão 3** — leitura, reprodução em fs/2fs/4fs e espectro de
   `handel.wav` (gera `x_handel` e `fs`, usados na Questão 6)
5. **Questão 5** — leitura e reprodução de `h_banheiro.wav` e
   `sinal_taca.wav` (gera `h_banheiro`, `fs_b`, `sinal_taca`, `fs_t`,
   usados na Questão 6)
6. **Questão 6** — convolução dos sinais das Questões 3 e 5 com
   `h_banheiro.wav`, simulando sua propagação no ambiente

A Questão 4 é respondida em texto no relatório (procedimento de
medição da resposta ao impulso de uma sala) e não possui célula de
código associada.

**Saídas:** cada célula exibe o gráfico correspondente diretamente
como saída (`plt.show()`) e, quando aplicável, um player de áudio
inline (`IPython.display.Audio`).

---
## Aula 02 — Amostragem

Análise espectral (via `calculate_spectrum()`) de sinais cossenoidais,
chirps e de áudio real; subamostragem e sobreamostragem (implementação
própria vs. `scipy.signal.resample()`); amostragem exatamente na
frequência de Nyquist e reconstrução por interpolação sinc e por
segurador de ordem zero (ZOH); espectro de sinais convoluídos com a
resposta ao impulso do banheiro.

**Pasta:** `aula-02/`

**Arquivos de dados necessários** (colocar em `aula-02/dados/`):

- `handel.wav`
- `h_banheiro.wav`
- `sinal_taca.wav`

**Ordem de execução das células** (reaproveitam variáveis entre si):

1. **Setup** — importações, funções utilitárias (`gerar_cosseno`,
   `gerar_chirp`, `ler_wav`, `tocar`, `plotar_tempo`) e
   `calculate_spectrum()`
2. **Questão 1** — espectro de cossenoides (500, 5000, 10000,
   50000 Hz)
3. **Questão 2** — espectro de chirps (linear, quadrático,
   logarítmico)
4. **Questão 3** — espectro de `handel.wav` (gera `x_handel` e
   `fs_handel`, usados nas Questões 4–8 e 10)
5. **Questões 4–5** — subamostragem própria (`subamostrar()`) e via
   `scipy.signal.resample()`, para M ∈ {2, 4, 8}
6. **Questões 6–7** — sobreamostragem própria (`sobreamostrar()`) e
   via `scipy.signal.resample()`, para L ∈ {2, 4, 8}
7. **Questão 8** — amostragem de x(t) = cos(2000πt) + sin(5000πt) na
   frequência de Nyquist e reconstrução por interpolação sinc e por
   segurador de ordem zero
8. **Questão 9** — espectro de `h_banheiro.wav` e `sinal_taca.wav`
   (gera `h_banheiro`, `fs_banheiro`, `sinal_taca`, `fs_taca`, usados
   na Questão 10)
9. **Questão 10** — convolução dos sinais das Questões 3 e 9 com
   `h_banheiro.wav` e espectro das respostas

**Saídas:** cada célula exibe o gráfico correspondente diretamente
como saída (`plt.show()`) e, quando aplicável, um player de áudio
inline (`IPython.display.Audio).

## Aula 03 — Transformada z

Resposta em frequência e diagrama de polos e zeros de sistemas LIT (uma função de transferência H(z) de 12ª ordem e uma família de seis filtros comb); resposta de cada sistema ao sinal `handel.wav`; projeto de filtros de recuperação (inversos) por inversão regularizada no domínio da frequência; projeto de aproximações FIR causais desses filtros de recuperação por mínimos quadrados, em diferentes ordens.

**Pasta:** `aula-03/`

**Notebook:** `aula-03.ipynb`

**Arquivos de dados necessários** (colocar em `aula-03/dados/`):

- `handel.wav`

**Ordem de execução das células** (reaproveitam variáveis entre si):

1. **Setup** — importações e funções utilitárias (`ler_wav`, `tocar`, `calculate_spectrum`, `plotar_polos_zeros`, `plotar_resposta_frequencia`, `aplicar_sistema`, `recuperar_dominio_frequencia`, `avaliar_recuperacao`, `obter_resposta_impulso`, `projetar_fir_inverso_lsq`, `aplicar_fir_inverso`)
2. **Leitura do sinal de áudio** — carrega `handel.wav` (gera `x_handel` e `fs_handel`, usados em todas as questões seguintes)
3. **Questão 1** — H(z) do enunciado: polos/zeros e resposta em frequência
4. **Questão 2** — resposta de H(z) ao sinal de áudio (gera `y1`, usado na Questão 3)
5. **Questão 3** — filtro de recuperação de H(z) da Questão 1 (polos/zeros e resposta em frequência do inverso ideal, recuperação, avaliação e audição)
6. **Questão 4** — polos/zeros e resposta em frequência dos 6 filtros comb, para a ∈ {0,7; 0,9} e L ∈ {1, 4, 10}
7. **Questão 5** — resposta de cada um dos 6 sistemas ao sinal de áudio (gera `respostas_comb`, usado na Questão 6)
8. **Questão 6** — filtros de recuperação para os 6 sistemas da Questão 4 (polos/zeros do inverso ideal, recuperação, avaliação e audição)
9. **Questão 7** — aproximações FIR por mínimos quadrados dos filtros de recuperação das Questões 3 e 6, em 4 ordens (8, 32, 128, 512), com gráfico de SNR de recuperação vs. ordem do filtro

**Saídas:** cada célula exibe o gráfico correspondente diretamente como saída (`plt.show()`) e, quando aplicável, um player de áudio inline (`IPython.display.Audio`); métricas de avaliação (MSE, SNR, correlação) são impressas no próprio notebook.

## Aula 04 — DFT e DCT

Comparação entre DTFT e DFT de diferentes comprimentos; análise de resolução espectral e das limitações do zero-padding; compressão de sinais 1-D (áudio) por DFT e por DCT com retenção de energia; análise da compactação de energia de imagens no domínio da DCT 2-D e compressão por blocos L×L, à semelhança do padrão JPEG.

**Pasta:** `aula-04/`

**Notebook:** `aula04.ipynb`

**Arquivos de dados necessários** (colocar em `aula-04/dados/`):

- `handel.wav`
- `sosias.jpg`

**Ordem de execução das células** (reaproveitam variáveis entre si):

1. **Setup** — importações e funções utilitárias (`ler_wav`, `ler_imagem_cinza`, `tocar`)
2. **Questão 1** — DTFT de x[n] = δ[n] − δ[n−1] + δ[n−2] − δ[n−3] comparada à DFT para N ∈ {4, 16, 64, 1024}
3. **Questão 2** — resolução espectral de x(t) = sin(2πt) + sin(2,2πt) amostrado a fs = 10 Hz: DFT com 64 e 128 amostras reais e com zero-padding até 128, 256 e 512 pontos
4. **Questão 3** — compressão de `handel.wav` por DFT e por DCT para r ∈ {99,5%; 99%; 90%; 75%; 50%}, com número de coeficientes, MSE e audição dos sinais comprimidos (define `manter_maiores_por_energia()`, usada também na Questão 5)
5. **Questão 4** — DCT 2-D de `sosias.jpg` e curva de energia acumulada (gera `imagem`, usada na Questão 5)
6. **Questão 5** — compressão da imagem por DCT em blocos, para L ∈ {8, 64} e r ∈ {95%, 50%}, com imagens reconstruídas, coeficientes retidos e MSE

**Saídas:** cada célula exibe o gráfico ou a imagem correspondente diretamente como saída (`plt.show()`) e, quando aplicável, um player de áudio inline (`IPython.display.Audio`); as métricas (coeficientes retidos, taxa de compressão e MSE) são impressas no próprio notebook.

**Dependência adicional:** a Questão 4 usa **Pillow** para leitura da imagem (`pip install pillow`), já incluído no `requirements.txt`.

## Aula 05 — DCT

Compressão de sinais 1-D (áudio) por DFT e por DCT com retenção de energia; análise da energia de uma imagem no domínio da DCT 2-D; compressão da imagem por DCT em blocos L×L, à semelhança do padrão JPEG.

> **Observação:** as três questões desta aula correspondem às Questões 3, 4 e 5 da Aula 04 (mesmas transformadas, mesmo critério de retenção de energia e mesmos parâmetros). O notebook da Aula 05 é autocontido: não depende de nenhum arquivo da Aula 04.

**Pasta:** `aula-05/`

**Notebook:** `aula-05.ipynb`

**Arquivos de dados necessários** (colocar em `aula-05/dados/`):

- `handel.wav`
- `sosias.jpg`

**Ordem de execução das células** (reaproveitam variáveis entre si):

1. **Setup** — importações e funções utilitárias (`ler_wav`, `ler_imagem_cinza`, `tocar`, `manter_maiores_por_energia`, `erro_quadratico_medio`)
2. **Questão 1** — compressão de `handel.wav` por DFT e por DCT para r ∈ {99,5%; 99%; 90%; 75%; 50%}, com número de coeficientes, MSE, taxa de compressão e audição dos sinais comprimidos
3. **Questão 2** — DCT 2-D de `sosias.jpg`: magnitude em escala logarítmica e curva de energia acumulada (gera `imagem`, usada na Questão 3)
4. **Questão 3** — compressão da imagem por DCT em blocos, para L ∈ {8, 64} e r ∈ {95%, 50%}, com imagens reconstruídas, coeficientes retidos, taxa de compressão e MSE

**Saídas:** cada célula exibe o gráfico ou a imagem correspondente diretamente como saída (`plt.show()`) e, quando aplicável, um player de áudio inline (`IPython.display.Audio`); as métricas (coeficientes retidos, taxa de compressão e MSE) são impressas no próprio notebook.

## Aula 06 — Transformadas de Wavelets

Transformada de Hadamard como base dos códigos de um sistema CDMA de 3 usuários, com ruído AWGN e código distorcido no receptor (probabilidade de erro simulada e teórica); resumo sobre transformadas de wavelets; decomposição de cinco estágios de um sinal não estacionário com a wavelet 7–9 (`bior4.4`); remoção de ruído do sinal `leleccum` por limiarização de coeficientes de wavelet (`db4`), comparada à limiarização na DFT.

**Pasta:** `aula-06/`

**Notebook:** `aula-06.ipynb`

**Arquivos de dados necessários** (colocar em `aula-06/dados/`):

- `leleccum.mat`

O sinal não estacionário da Questão 3 não precisa de arquivo: é gerado no próprio notebook com o código do script `non_stationary_signal.ipynb` do repositório da disciplina. A função `calculate_spectrum()` usada é a fornecida pelo professor nesse mesmo repositório.

**Ordem de execução das células** (reaproveitam variáveis entre si):

1. **Setup** — importações, `calculate_spectrum()` e `q_func()` (função Q)
2. **Questão 1** — CDMA com Hadamard: (a) mensagens, códigos (linhas 1, 2 e 3 de H8) e sinais codificados, com espectros; (b) sinal recebido e seu espectro para σ² ∈ {10⁻³, 10⁻², 10⁻¹, 1}; (c) dedução em notação vetorial; (d) estimativa m̂ e probabilidade de erro × σ² por Monte Carlo (1,2 milhão de bits), comparada a Q(√(8/σ²)); (e) dedução do efeito do código distorcido; (f) probabilidade de erro × σ² com código distorcido, comparada a Q(√(8/(3σ²)))
3. **Questão 2** — resumo sobre wavelets: respondido no relatório; o notebook traz só duas ilustrações (funções de escala e de wavelet; divisão do plano tempo–frequência da STFT × wavelet diádica)
4. **Questão 3** — sinal não estacionário: (a) código do script, tabelas de segmentos e transientes, sinal anotado e espectro; (b) filtros de análise e de síntese da `bior4.4`; (c) decomposição de cinco estágios com escala de amostras normalizada e participação de cada subfaixa na energia de cada segmento (define `plotar_decomposicao()`, usada também na Questão 4)
5. **Questão 4** — remoção de ruído em `leleccum`: (a) sinal e espectro; (b) filtros da `db4`; (c) decomposição de cinco estágios; (d) limiarização dos coeficientes (limiar universal, variação do limiar α, suave × dura, com e sem a aproximação); (e) limiarização na DFT e comparação com a wavelet para o mesmo número de coeficientes não nulos

**Dependências entre células:** a Questão 4 usa `plotar_decomposicao()`, definida na Questão 3(c); portanto, execute a Questão 3 antes da Questão 4. A Questão 4(e) usa variáveis definidas na Questão 4(d).

**Reprodutibilidade:** as sementes dos geradores aleatórios são fixas (42, 1, 2, 3, 4 e 7), de modo que os resultados numéricos e as figuras do relatório são reproduzíveis. As simulações de Monte Carlo da Questão 1 podem levar algumas dezenas de segundos.

**Saídas:** cada célula exibe o gráfico correspondente diretamente como saída (`plt.show()`); as métricas (probabilidade de erro, energia por subfaixa, resíduo, rugosidade e viés) são impressas no próprio notebook.

## Aula 07 — Projeto de Filtros IIR

Projeto de filtros IIR a partir de blocos básicos de 2ª ordem (passa-baixas, passa-altas, passa-faixas e notch), com zeros sobre a circunferência unitária e polos complexos conjugados r·e^(±jωc); passa-faixas por cascata e rejeita-faixas por paralelo de blocos; quantização dos coeficientes (forma direta × blocos); e remoção de interferências tonais e ruído branco do áudio `handel.wav` com uma cascata de blocos de 2ª ordem.

**Pasta:** `aula-07/`

**Notebook:** `aula-07.ipynb`

**Arquivos de dados necessários** (colocar em `aula-07/dados/`):

- `handel.wav` (usado apenas na Questão 5; as Questões 1 a 4 não usam arquivos)

A função `calculate_spectrum()` usada é a fornecida pelo professor no repositório da disciplina (`gele7317-proc-sin`).

**Ordem de execução das células** (reaproveitam variáveis e funções entre si):

1. **Setup** — importações, `calculate_spectrum()`, `ler_wav()`, `tocar()` e as funções de projeto e análise dos blocos: `projetar_bloco()` (tipos `lpf`, `hpf`, `bpf` e `notch`, com normalização de ganho), `combinar_cascata()`, `combinar_paralelo()`, `zeros_polos()`, `resposta()`, `em_db()`, `imprimir_hz()`, `desenhar_pz()` e `bordas_3db()`
2. **Questão 1** — blocos de 2ª ordem com fs = 20 kHz: (a) passa-baixas em 1000 Hz; (b) passa-altas em 2000 Hz; (c) passa-faixas em 7000 Hz; (d) notch em 3000 Hz. Cada item traz H(z), módulo, fase, diagrama de polos e zeros e a varredura de r ∈ {0,5; 0,7; 0,9; 0,95; 0,99} com tabela de pico, frequência de −3 dB e largura de banda (define `estudo_r()` e `F_PLOT`, usados nas questões seguintes)
3. **Questão 2** — passa-faixas de 6 a 8 kHz por cascata de passa-altas (6000 Hz) e passa-baixas (8000 Hz), com r = 0,6: projeto direto (A) e projeto com ângulos dos polos ajustados para que as bordas de −3 dB caiam em 6000 e 8000 Hz (B), comparados ao bloco único da Questão 1(c) com a mesma largura de banda (define `cascata_q2()` e `blocos_q2`, usados na Questão 4)
4. **Questão 3** — rejeita-faixas de 1 a 4 kHz por paralelo de passa-baixas (1000 Hz) e passa-altas (4000 Hz), com r = 0,5 e s = +1: varredura de r e do sinal s do ramo passa-altas, e comparação com o notch da Questão 1(d) (define `paralelo_q3()` e `blocos_q3`, usados na Questão 4)
5. **Questão 4** — quantização dos coeficientes dos filtros das Questões 2 e 3 com b ∈ {2, 4, 8, 16, 32} bits, na forma direta (filtro resultante) e bloco a bloco, com estabilidade, erro de resposta, deslocamento de polos e zeros e estudo de sensibilidade para r ∈ {0,6; 0,9; 0,99} (define `quantizar()`, `avaliar_quantizacao()`, `plotar_quant_resposta()` e `plotar_quant_pz()`, usadas na Questão 5g)
6. **Questão 5** — remoção de interferências em `handel.wav` (fs = 8192 Hz): (a) sinal contaminado por tons de 100 Hz e 2000 Hz e ruído branco com σ² ∈ {10⁻², 10⁻¹, 1}, no tempo e em frequência, com players de áudio; (b) análise espectral (detectabilidade dos tons e energia acumulada do sinal); (c) projeto da cascata (notch em 100 Hz com r = 0,995, notch em 2000 Hz com r = 0,98 e passa-baixas em 3500 Hz com r = 0,6), com varreduras que justificam os parâmetros; (d) filtragem e comparação de x, y e x̂ no tempo e em frequência; (e) SNR, MSE, potência de ruído residual e de distorção; (f) audição dos sinais recuperados; (g) quantização com b ∈ {2, 4, 8, 16} bits (e 10 e 12 na tabela), forma direta de 6ª ordem × cascata

**Dependências entre células:** a Questão 4 usa `blocos_q2`, `blocos_q3`, `cascata_q2()` e `paralelo_q3()`, definidos nas Questões 2 e 3, e `F_PLOT`, definido na Questão 1; a Questão 5(g) usa as funções de quantização da Questão 4. Execute as células em ordem, a partir do Setup.

**Reprodutibilidade:** o ruído branco da Questão 5 é gerado de um vetor-base N(0, 1) com semente fixa (0), multiplicado por √σ², de modo que apenas a variância muda entre os casos e os resultados numéricos são reproduzíveis.

**Saídas:** cada célula exibe o gráfico correspondente diretamente como saída (`plt.show()`) e, na Questão 5, players de áudio inline (`IPython.display.Audio`); as tabelas e métricas (largura de banda, profundidade de rejeição, estabilidade, SNR, MSE) são impressas no próprio notebook.

## Aula 08 — Projeto de Filtros FIR

Projeto de filtros FIR pelo método das janelas com **implementação própria**, sem funções prontas de projeto de filtro (janelas, respostas ao impulso ideais, resposta em frequência por FFT com zero-padding, cálculo dos zeros e quantização dos coeficientes são escritos no notebook); filtros passa-baixas, passa-altas, passa-faixas e rejeita-faixas com seis janelas e três ordens; filtros projetados a partir de respostas de módulo dadas, com dedução da resposta ao impulso ideal; e remoção das interferências tonais e do ruído branco do áudio `handel.wav` com FIR, comparada ao sistema IIR da Aula 07.

**Pasta:** `aula-08/`

**Notebook:** `aula-08.ipynb`

**Arquivos de dados necessários** (colocar em `aula-08/dados/`):

- `handel.wav` (usado apenas na Questão 3; as Questões 1 e 2 não usam arquivos)

> **Observação:** a figura (b) da Questão 2 usa ωc sem informar seu valor. No notebook adotou-se fc = 1000 Hz com fs = 20 kHz (ωc = π/10 rad, o mesmo corte da Questão 1a); o valor é um parâmetro definido no início da Questão 2 e pode ser alterado.

**Ordem de execução das células** (reaproveitam variáveis e funções entre si):

1. **Setup** — importações e funções próprias: as seis janelas (`janela_retangular()`, `janela_triangular()`, `janela_bartlett()`, `janela_hann()`, `janela_hamming()` e `janela_blackman()`, reunidas em `JANELAS`), as respostas ao impulso ideais (`hd_passa_baixas()`, `hd_passa_altas()`, `hd_passa_faixas()` e `hd_rejeita_faixas()`), `projetar_fir()`, `resposta_frequencia()`, `zeros_e_polos_fir()`, `desenhar_pz()`, `ler_wav()` e `tocar()`; as janelas próprias são validadas contra as do NumPy (usadas somente para conferência)
2. **Questão 1** — filtros com fs = 20 kHz, ordens M ∈ {20, 50, 100} e janelas retangular, triangular, Bartlett, Hamming, Hann e Blackman: (a) passa-baixas em 1000 Hz; (b) passa-altas em 2000 Hz; (c) passa-faixas de 500 a 2000 Hz; (d) rejeita-faixas de 1000 a 2500 Hz. Cada item traz tabelas de ondulação na banda de passagem, atenuação mínima na banda de rejeição e ganho nas frequências de corte (medidas fora de uma banda de guarda de ±3·fs/M Hz em torno de cada corte, comparáveis entre janelas e ordens) e as figuras de resposta ao impulso, diagrama de polos e zeros e resposta em frequência. Inclui uma verificação da fase linear (atraso de M/2 amostras)
3. **Questão 2** — filtros a partir das respostas de módulo da figura do enunciado: (a) degraus 2/1, (b) triângulo e (c) rampa com patamar. Dedução da resposta ao impulso ideal em forma fechada, conferida contra a integral numérica, e projeto com M ∈ {50, 100} e janelas retangular, triangular, Hamming, Hann e Blackman, com resposta ao impulso, polos e zeros e módulo comparado ao ideal (erro RMS e erro máximo fora da guarda das descontinuidades)
4. **Questão 3** — remoção de interferências em `handel.wav` (fs = 8192 Hz): contaminação por tons de 100 Hz e 2000 Hz e ruído branco com σ² ∈ {10⁻², 10⁻¹, 1} (mesma semente da Aula 07); sistema de FIR em cascata (dois filtros rejeita-faixas estreitos em torno de 100 Hz e 2000 Hz e um passa-baixas em 3500 Hz, com janela de Hamming), com ordens escolhidas por varredura (por exemplo, M = 1000 para o rejeita-faixas de 100 Hz, M = 500 para o de 2000 Hz e M = 100 para o passa-baixas, pela resolução em frequência necessária aos tons); o sistema IIR da Aula 07 é recalculado no próprio notebook, nas mesmas condições, para a comparação. Itens: (a) projeto, polos e zeros e resposta em frequência de cada filtro e da cascata, comparados aos filtros IIR; (b) filtragem (com compensação do atraso de M/2 amostras de cada filtro) e comparação de x, y e x̂ no tempo e em frequência; (c) SNR, MSE, potência de ruído residual e de distorção, FIR × IIR; (d) audição dos sinais; (e) quantização dos coeficientes com b ∈ {2, 4, 8, 16} bits, no filtro completo (forma direta) e em cada filtro da cascata, com resposta em frequência, posição dos zeros, estabilidade e SNR, comparados aos resultados IIR da Aula 07

**Dependências entre células:** as Questões 1 e 2 dependem apenas do Setup; a Questão 3 usa as janelas, `projetar_fir()`, `resposta_frequencia()` e `desenhar_pz()` do Setup. Execute as células em ordem, a partir do Setup. Todo filtro FIR é estável (todos os polos ficam em z = 0), de modo que a análise de estabilidade na quantização se resume à posição dos zeros.

**Reprodutibilidade:** o ruído branco da Questão 3 usa um vetor-base N(0, 1) com semente fixa (0), multiplicado por √σ², como na Aula 07, o que permite comparar os resultados FIR e IIR com a mesma realização de ruído.

**Saídas:** cada célula exibe o gráfico correspondente diretamente como saída (`plt.show()`) e, na Questão 3, players de áudio inline (`IPython.display.Audio`); as tabelas e métricas (ondulação, atenuação de rejeição, erro em relação ao ideal, SNR, MSE) são impressas no próprio notebook.


## Resultados

Os resultados apresentados nos relatórios de cada aula podem ser
reproduzidos executando os notebooks disponíveis nas pastas
correspondentes, desde que os arquivos de dados indicados estejam
presentes em `dados/`.

## Autores

Isaque Soares, Guilherme Archanjo e Marcelo Auday

CEFET-RJ
