# Declaração de uso de IA

Ferramenta: Claude Opus 5.5 (Anthropic).
Os fins seguem a lista de usos aceitos pelo professor:
1. formatação e correção do texto;
2. equações, tabelas e figuras;
3. bibliografia;
4. código.

A análise dos resultados e as conclusões são de autoria própria.

## TC1
- Item 4 (código): estrutura do notebook; simulação do AR(2) (laço explícito e `lfilter`); checagem de estacionariedade; média e variância amostrais e teóricas; gráficos com `plot` e `stem`.
- Item 2 (equações): equações em LaTeX do modelo AR(2), da condição de estacionariedade e da variância teórica.
- Item 4 (código): resposta ao impulso, Monte Carlo do erro da média e comparação conjunto × tempo (Seções 3.1 a 3.3).
- Item 4 (código): FAC normalizada e não normalizada (Eq. 38), FAC teórica do AR(2) por recursão, histograma com a gaussiana teórica, gráfico Q-Q, assimetria e curtose (Tarefas 3 e 4).
- Item 4 (código): Monte Carlo da assimetria e da curtose (Seção 5.1); Yule-Walker com `toeplitz` e conferência por Monte Carlo (Tarefa 5); resíduos, FAC com faixa de 95%, histograma e dispersão medido × predito (Tarefa 6).
- Item 1 (texto): organização e correção das discussões das Tarefas 3 e 4, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 1 (texto): organização e correção das discussões das Tarefas 1 e 2, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 1 (texto): organização e correção das discussões das Tarefas 5 e 6, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 4 (código) e Item 2 (equações): dedução das equações de Yule-Walker (Seção 6) e contraexemplo AR(1) na FAC dos resíduos (Seção 7.1).
- Item 4 (código): detector com substituição do valor anômalo pela previsão (Seção 8.3), sugerido pelo tutor e aprovado pelo aluno.
- Item 1 (texto): organização e correção da discussão da Tarefa 7, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 2 (equações): dedução da média e da variância teóricas do AR(2) (Seção 1).
- Item 1 (texto): organização e correção da introdução e da fundamentação teórica (Seção 1), a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 4 (código) e Item 2 (equações e tabela): células da Tarefa 7 (geração dos dados de teste com outliers, detector por limiar no resíduo, métricas, análise dos falsos positivos e curva de variação do limiar), com as escolhas de interpretação do enunciado aprovadas pelo aluno.

## TC2
- Item 4 (código): estrutura do notebook; leitura do áudio (download automático do repositório), propriedades do sinal, espectro de energia, geração do ruído gaussiano, SNR e gráficos (Tarefas 1 e 2). Conversão .ogg → .wav com ffmpeg.
- Item 2 (equações): modelo do sinal ruidoso e definição da SNR.
- Item 4 (código): normalização da voz pela potência e Seção 2.1 (comparação com filtro passa-baixa ideal); suavização exponencial e média móvel centrada com busca em grade, resposta em frequência e comparação (Tarefas 3 e 4).
- Item 1 (texto): organização e correção das discussões das Tarefas 1 a 5 e da introdução, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 4 (código): análise de robustez do melhor filtro com potência de ruído variável e L fixo/reotimizado (Tarefa 5).

## TC3
- Item 4 (código): estrutura do notebook; simulação do sinal, gráfico do trecho inicial com referência contínua e envoltória, FAC com envoltória teórica (itens 1.1 e 1.2).
- Item 2 (equações): definição do sinal e da FAC.
- Item 1 (texto): organização e correção das discussões dos itens 1.1 e 1.2, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 4 (código): DEP pelo periodograma com escala de potência, picos e conferência da potência total (item 1.3).
- Item 4 (código) e Item 2 (equações): geração do ruído branco gaussiano, SNR e gráfico do trecho ruidoso (item 2.1); gravação dos áudios WAV com escala comum (item 2.2).
- Item 1 (texto) e Item 2 (equações): organização e correção da discussão do item 1.3 e formatação da demonstração do item 1.4, a partir das respostas do aluno; o aluno revisou e aprovou.
- Item 4 (código): busca em grade dos filtros passa-baixa, resposta em frequência, passa-faixa extra para comparação e áudio filtrado (item 2.3); FAC e DEP do sinal ruidoso (item 2.4).
- Item 1 (texto): organização e correção das discussões dos itens 2.1 a 2.4, a partir das respostas do aluno (respostas curtas e de múltipla escolha); o aluno revisou e aprovou.
- Item 1 (texto): organização da introdução, a partir das respostas do aluno; o aluno revisou e aprovou.

## Revisão final (TC1, TC2 e TC3)
- Item 1 (texto) e Item 4 (código): revisão dos três notebooks contra os enunciados, com correção de números, termos técnicos e forma (parágrafos no TC3), rótulos dos eixos da FAC e seção de declaração de uso de IA em cada notebook; cada correção foi aprovada pelo aluno. Geração dos PDFs e dos arquivos ZIP.
