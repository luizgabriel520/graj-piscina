# GRAJ — Controle de Tratamento da Piscina

Sistema estático (um único `index.html`, sem build, sem dependências externas) para controle do tratamento da piscina do GRAJ.

- **Volume fixo:** 430.000 litros (430 m³) — não editável.
- **Operador único:** sem painel administrativo, sem login, sem multiusuário.
- **Produtos (apenas os 7):** Cloro granulado HTH, Algicida Manutenção, Algicida Choque, Elevador de pH, Elevador de Alcalinidade, Ultra Clear, Solução Água Turva.
- **Faixas ideais:** pH 7,2–7,6 · cloro livre 1,0–3,0 ppm · alcalinidade 80–120 ppm · água cristalina.
- **Dados:** salvos no `localStorage` deste navegador (`graj_piscina_v1`). Começa vazio — nenhuma medição, estoque ou gráfico inventado.

## Como usar (ativação)

1. Abra o site e vá em **Configurações**: preencha o nome do responsável.
2. Em **Configurações → Produtos**, preencha para cada produto o estoque real, o estoque mínimo e os dados técnicos do rótulo — principalmente a **regra de dosagem** (modo, parâmetro, quantidade, unidade, volume de referência em litros, efeito e fonte) e o **tempo de espera**.
3. Sem a regra de dosagem completa, a **Calculadora de Dosagem** bloqueia o cálculo exato e exibe a mensagem de segurança — por desenho, nunca inventa dosagem.
4. Registre a medição em **Medições**, calcule, registre a **Aplicação** (dá baixa automática no estoque) e faça uma **nova medição** antes de liberar o banho. A liberação exige medição de hoje dentro de todas as faixas, água cristalina, sem turbidez/algas/odor forte, sem tempo de espera pendente e sem bloqueio manual.

## Seções

Dashboard · Medições · Calculadora de Dosagem · Plano Semanal · Aplicações · Estoque · Histórico · Checklist · Relatórios · Configurações.

Relatórios exportam CSV e imprimem (PDF pela impressão). Backup exporta/restaura JSON em Relatórios ou Configurações — o plano semanal (edições e marcações de feito da semana) vai junto no backup.

## Plano Semanal (v1.2)

- **Para que serve cada produto:** Cloro HTH (desinfecção diária), Algicida Manutenção (prevenção de algas), Algicida Choque (choque contra algas/água verde), Elevador de pH (corrige pH baixo), Elevador de Alcalinidade (corrige alcalinidade baixa e estabiliza o pH), Ultra Clear (clarificante) e Solução Água Turva (corretivo para água turva).
- **Tabela Seg–Dom:** cada dia mostra tratamento, produto, finalidade/por quê, quantidade e status. A rotina padrão é: medir todos os dias + cloro de manutenção conforme a medição; Algicida Manutenção 1x na semana (sugerido na Quarta, o dia pode ser mudado); no Sábado, revisar estoque, histórico e checklist. Cada dia pode ser editado (tratamento, produto, observações) e o plano pode ser restaurado para o padrão.
- **Somente se necessário (nunca dose fixa semanal):** Algicida Choque (algas/água verde), Elevador de pH (pH < 7,2), Elevador de Alcalinidade (alcalinidade < 80 ppm), Solução Água Turva (água turva) e Ultra Clear (água não cristalina).
- **Quantidade — nunca é um número fixo:** ela só é calculada com a regra de dosagem do rótulo cadastrada em Configurações + a última medição. Sem a regra, aparece “Cadastrar regra do rótulo” com a mensagem de bloqueio; sem medição, “Medir antes de calcular”; se o parâmetro já está no ideal, “Não precisa aplicar”. Quando calculada, mostra a quantidade, a unidade, a fórmula e a fonte do rótulo.
- **Por linha:** “Registrar aplicação” abre Aplicações com o produto (e a quantidade calculada, quando houver) já preenchidos; “Marcar como feito” registra a conclusão daquele dia na semana atual — nunca é marcado sozinho pelo horário. O progresso da semana aparece no Dashboard.

## Publicação

- **GitHub:** suba o conteúdo desta pasta (`index.html`, `netlify.toml`, `README.md`) para um repositório.
- **Netlify:** conecte o repositório (ou arraste a pasta em *Deploys*). O `netlify.toml` já define a publicação a partir da raiz, sem comando de build.
- Não há backend, variáveis de ambiente ou serviços pagos.
