# ColdMonitor – dados

Tabela de desempenho usada pela aba **Upgrades** do ColdMonitor.

- `benchmarks.json` – índices aproximados de desempenho em jogos (1080p) de GPUs e CPUs.
  GPU: RTX 3060 12 GB = 100. CPU: Ryzen 7 5700X = 100.
- `benchmarks.json.sha256` – hash para o ColdMonitor conferir o download.

O ColdMonitor baixa este arquivo uma vez por semana e só aceita uma versão válida,
com hash conferido e mais nova que a que já tem.

Os índices são aproximações compiladas de análises públicas: servem para comparar
peças, não para prever FPS exato.

## Meta do Apoiar

- `apoio.json` – meta mostrada como barra na janela **Apoiar** do ColdMonitor:
  texto da meta em pt/en/es, `objetivo` e `arrecadado` (em R$; o app mostra só a porcentagem).
  Para atualizar, edite `arrecadado` e faça commit. O app relê no máximo a cada 6 h.
