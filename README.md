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
4. Registre a medição em **Medições** — assim que você digita os resultados, o painel **“Recomendação imediata”** já mostra o que jogar na piscina (produto, quantidade, finalidade e instruções). Registre a **Aplicação** (dá baixa automática no estoque) e faça uma **nova medição** antes de liberar o banho. A liberação exige medição de hoje dentro de todas as faixas, água cristalina, sem turbidez/algas/odor forte, sem tempo de espera pendente e sem bloqueio manual.

## Seções

Dashboard · Medições · Calculadora de Dosagem · Plano Semanal · Aplicações · Estoque · Histórico · Checklist · Relatórios · Configurações.

Relatórios exportam CSV e imprimem (PDF pela impressão). Backup exporta/restaura JSON em Relatórios ou Configurações — o plano semanal (edições e marcações de feito da semana) vai junto no backup.

## Recomendação imediata (v1.3)

- Ao digitar pH, cloro, alcalinidade, aparência, algas, turbidez e odor no formulário de **Medições**, o painel **“Recomendação imediata — o que jogar na piscina”** atualiza na hora, antes mesmo de salvar. Depois de salvar, o mesmo resultado aparece como cartão na tela de Medições e no Dashboard, em **“O que aplicar agora”** (com base na última medição).
- Cada condição fora do ideal gera uma linha com: parâmetro + valor medido × ideal, produto, quantidade, finalidade/por quê e instruções/tempo de espera do rótulo.
  - pH < 7,2 → Elevador de pH. pH > 7,6 → aviso: nenhum dos 7 produtos cadastrados baixa o pH — nunca se recomenda elevador de pH com pH alto, e nenhum redutor foi inventado.
  - Cloro livre < 1,0 ppm → Cloro granulado HTH. Cloro > 3,0 ppm → aviso, sem aplicar cloro.
  - Alcalinidade < 80 ppm → Elevador de Alcalinidade. Alcalinidade > 120 ppm → aviso, nenhum dos 7 produtos baixa a alcalinidade.
  - Água turva → Solução Água Turva (preferida para turbidez; Ultra Clear só para água sem transparência, sem turbidez e sem algas — nunca os dois juntos sem base no rótulo).
  - Algas / água verde → Algicida Choque.
  - Odor forte → aviso para verificar cloro/pH e filtração; nenhum produto é prescrito só pelo odor.
  - Tudo dentro do ideal → cartão verde “Nada a aplicar agora”.
- **Quantidade — nunca inventada:** vem só da regra de dosagem do rótulo (Configurações) + valor medido + volume fixo de 430.000 L, pela mesma função usada pelo Plano Semanal e pela Calculadora. Sem a regra, a linha mostra “Cadastrar regra do rótulo” com a mensagem exata de bloqueio.
- Cada linha tem **“Registrar aplicação”** (abre Aplicações com produto e quantidade calculada pré-preenchidos) e **“Ver na calculadora”** (abre a Calculadora com os mesmos valores). Após registrar a aplicação, a recomendação atualiza e a piscina fica bloqueada até nova medição, conforme as 10 regras de liberação.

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
