# Processos Estocásticos: Trabalhos Computacionais

Engenharia de Computação, UFC. Prof. Dr. Guilherme de Alencar Barreto. Semestre 2026.2.
Aluno: Lucca Dall'Olio.

| TC | Tema | Notebook |
|---|---|---|
| TC1 | Simulação de processos AR(p), estimação por Yule-Walker e detecção de anomalias | `tc1/` |
| TC2 | Filtragem passa-baixa de sinais de áudio (suavização exponencial e médias móveis) | `tc2/` |
| TC3 | Sinal periódico com ruído: filtragem, FAC e DEP | `tc3/` |

## Como executar

Cada notebook é autocontido e roda no Google Colab sem que seja preciso enviar arquivos.
Dados externos, como o áudio do TC2, são baixados pelo próprio notebook.

Para rodar localmente:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt notebook
jupyter notebook
```

## Uso de IA

Ver [`uso_de_ia.md`](uso_de_ia.md).
