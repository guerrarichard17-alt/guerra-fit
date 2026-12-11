# Guerra Fit

App pessoal de treino e dieta (PWA estático, publicado no GitHub Pages).
Todos os dados ficam só no `localStorage` do navegador.

Links:

- App: https://guerrarichard17-alt.github.io/guerra-fit/
- Evolução: https://guerrarichard17-alt.github.io/guerra-fit/analise.html
- Comparar backup: https://guerrarichard17-alt.github.io/guerra-fit/analise_logs.html

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | App principal: Setup, Dieta, Treino, Compras, Máquinas e Cargas |
| `exercicios.js` | Biblioteca de exercícios usada pelas três páginas |
| `analise.html` | Dashboard de evolução das cargas (1RM estimado, semanas, CSV) |
| `analise_logs.html` | Compara um backup antigo com os dados atuais |
| `analise.css` | Estilo das páginas de análise |
| `manifest.json`, `guerra-fit-icon.svg` | PWA e ícone |

## Dados no navegador

- `guerra_fit_setup`: perfil (peso, altura, idade, sexo, objetivo, dieta, horário base e agenda da semana com RPE).
- `guerra_fit_treinos`: lista de cargas `{ data, exercicioId, cargaMaxima, repeticoes }`.

## Backup

Na aba **Cargas**:

- **Exportar backup (.json)** baixa `guerra_fit_backup_AAAA-MM-DD.json` com setup e cargas. Guarde semanalmente (por exemplo numa pasta `logs/` deste repositório).
- **Importar backup (.json)** junta um backup aos dados atuais, sem duplicar registros.
- **Copiar resumo da semana para o chat** copia um texto curto com perfil, dias treinados e melhor carga por exercício (com PR ou queda), para colar no chat de academia.

## Cálculos

- TMB: Mifflin-St Jeor, com ajuste por sexo (+5 masculino, −161 feminino).
- 1RM estimado: Epley, `carga × (1 + reps / 30)`.

No iPhone, abra no Safari e use **Adicionar à Tela de Início**.
