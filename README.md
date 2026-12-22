# GRAJ — Controle de Tratamento da Piscina

Sistema estático (um único `index.html`, sem build, sem dependências externas) para controle do tratamento da piscina do GRAJ.

- **Volume fixo:** 430.000 litros (430 m³) — não editável.
- **Operador único:** sem painel administrativo, sem login, sem multiusuário.
- **Produtos (apenas os 8):** Cloro granulado HTH, Algicida Manutenção, Algicida Choque, Elevador de pH, Elevador de Alcalinidade, Ultra Clear, Solução Água Turva e HTH Clarifica Maxfloc (clarificante — confirmado por Luiz em 22/12/2026, v1.5).
- **Faixas ideais:** pH 7,2–7,6 · cloro livre 1,0–3,0 ppm · alcalinidade 80–120 ppm · água cristalina.
- **Dados:** salvos no `localStorage` deste navegador (`graj_piscina_v1`). Começa vazio — nenhuma medição, estoque ou gráfico inventado.

## Dados técnicos HTH (v1.4)

Todos os 8 produtos são da marca **HTH** (confirmado por Luiz em 22/12/2026) e já vêm com os dados técnicos do rótulo cadastrados no código — um navegador novo já calcula as doses sem precisar cadastrar nada. Os dados continuam editáveis em **Configurações → Produtos** (corrija ali se o seu produto for outro modelo HTH ou de outra marca). Se a regra de um produto for apagada, a calculadora, a recomendação imediata e o plano voltam a bloquear o cálculo com a mensagem de segurança.

| Produto (nome oficial HTH) | Regra do rótulo | Para 430.000 L | Fonte |
|---|---|---|---|
| Cloro Concentrado Tradicional HTH (hipoclorito de cálcio, 65% cloro ativo) | Manutenção 4 g/1.000 L, dia sim dia não, ao final do dia; choque 14 g/1.000 L | Manutenção 1.720 g · choque 6.020 g | hth.com.br/produtos/cloro-concentrado-tradicional |
| HTH Previne Água Verde (Algicida Manutenção) | 5 ml/1.000 L, 1x/semana, 10 min após o cloro | 2.150 ml/semana | blog.hth.com.br — Hora do Algicida; rótulo HTH |
| HTH Solução Água Verde — Algicida Choque | 7 ml/1.000 L; escovar, recircular 6 h, repouso 8–12 h, aspirar em DRENAR, depois cloro | 3.010 ml · espera 12 h | blog.hth.com.br; rótulo HTH |
| HTH Elevador de pH Pó (barrilha) | Tabela por faixa: pH 6,8–7,0 → 5,0 g/m³; pH < 6,8 → 10,0 g/m³ | 2.150 g / 4.300 g · espera 6 h | hth.com.br/produtos/elevador-de-ph-po |
| HTH Elevador de Alcalinidade (pH Estável) | 17 g/1.000 L elevam ~10 ppm | 7.310 g por 10 ppm (ex.: 60 → 100 ppm = 29.240 g) · espera 1 h | hth.com.br/produtos/elevador-de-alcalinidade |
| HTH Ultra Clear (algicida + decantador, sem cobre) | 10 ml/1.000 L, 1x/semana, 10 min após o cloro | 4.300 ml/semana · espera 1 h | rótulo HTH |
| HTH Solução Água Turva | 20 ml/1.000 L; ajustar alcalinidade/pH antes, recircular 5–10 min, repouso 12 h, aspirar em DRENAR, depois supercloração | 8.600 ml · espera 12 h | hth.com.br/como-tratar/agua-turva; blog.hth.com.br |
| HTH Clarifica Maxfloc | Manutenção (água opaca): 1,5 ml/1.000 L, 1x/semana, filtração ligada, 10 min após o cloro, alcalinidade 80–120 ppm e pH 7,0–7,4. Água suja (fundo visível): 6 ml/1.000 L, recircular 5–10 min, repouso 12 h, aspirar em DRENAR. Água muito suja (fundo não visível): NÃO usar Maxfloc — usar Solução Água Turva | Manutenção 645 ml/semana · água suja 2.580 ml · espera 1 h | hth.com.br/produtos/clarifica-maxfloc |

- **Lacuna do elevador de pH — não inventada:** a tabela HTH não especifica dose para **pH 7,0–7,2** (a faixa ideal HTH é 7,0–7,4; a do sistema é 7,2–7,6). Nessa faixa o sistema **não calcula dose** e mostra: “HTH não especifica dose para pH 7,0–7,2 — meça novamente após 6 h de filtração e consulte o rótulo.” A regra antiga de teste (100 g/10.000 L por 0,1 de pH) foi removida — nunca foi regra de rótulo.
- **Cloro — premissa registrada:** o cloro está cadastrado como **Cloro Concentrado Tradicional HTH (65%)**. Se o balde for o **Pace Ação Total**, avise — a dose de choque muda. O aviso aparece em Configurações e no resultado da calculadora do cloro.
- **Modos de regra:** dose fixa por volume (cloro, algicidas, Ultra Clear, Solução Água Turva), por variação (Elevador de Alcalinidade: 17 g/1.000 L por 10 ppm) e **por faixa** (Elevador de pH HTH). Calculadora, recomendação imediata e Plano Semanal usam a mesma função de dosagem.
- **Unidades:** a dose é calculada em g/ml e o estoque é controlado em kg/L — ao pré-preencher uma aplicação, o sistema converte (g→kg, ml→L) para a baixa de estoque ficar certa.
- **Migração:** navegadores que já usavam o sistema antes da v1.4 (regras vazias) recebem os dados HTH automaticamente ao abrir o site, sem perder estoque, medições ou aplicações — a migração é salva no `localStorage` na primeira abertura.

## Estoque real (v1.5)

Quantidades informadas por Luiz em 22/12/2026, já cadastradas como padrão no código — um navegador novo já mostra o estoque real. O **mínimo sugerido = 1 dose/tratamento completo** para 430.000 L (editável em Estoque/Configurações). A cobertura é calculada da regra do rótulo; produtos com menos de 1 dose aparecem com o alerta **“Abaixo de 1 dose”** no Estoque e no Dashboard — sem esconder o problema.

| Produto | Estoque real | Mínimo sugerido | Cobertura |
|---|---|---|---|
| Cloro Concentrado Tradicional HTH | 15 kg | 6,02 kg (1 choque) | 8,72 manutenções (2,49 choques) |
| HTH Previne Água Verde (Algicida Manutenção) | 10 L | 2,15 L | 4,65 semanas |
| HTH Solução Água Verde — Algicida Choque | 1 L | 3,01 L | 0,33 tratamento ⚠️ abaixo de 1 dose |
| HTH Elevador de pH Pó | 3,5 kg | 4,30 kg | 0,81 dose (pH < 6,8) · 1,63 doses (pH 6,8–7,0) ⚠️ abaixo de 1 dose na faixa maior |
| HTH Elevador de Alcalinidade (pH Estável) | 10 kg | 7,31 kg | 1,37 passos de 10 ppm |
| HTH Ultra Clear | 3 L | 4,30 L | 0,70 semana ⚠️ abaixo de 1 dose |
| HTH Solução Água Turva | 2 L | 8,60 L | 0,23 tratamento ⚠️ abaixo de 1 dose |
| HTH Clarifica Maxfloc | 5 L | 2,58 L (1 dose de água suja) | 7,75 semanas de manutenção (1,94 tratamentos de água suja) |

- **Migração:** navegadores que já usavam o sistema recebem o estoque real e os mínimos sugeridos só onde o estoque ainda está vazio — um estoque que o usuário já digitou (e seu mínimo) nunca é sobrescrito. A migração é salva no `localStorage` na primeira abertura.
- **Baixa de estoque:** cada aplicação registrada dá baixa automática (com conversão g→kg e ml→L) e a cobertura é recalculada na hora.
- **“Clarificante 5 L” resolvido:** era o **HTH Clarifica Maxfloc** (confirmado por Luiz em 22/12/2026) — virou o 8º produto do sistema, com regra própria e estoque de 5 L.

## Correção v1.5.1 — Maxfloc não aparecia na calculadora

**Bug relatado por Luiz em 22/12/2026:** “Não tá aparecendo para calcular a quantidade de clarificante na calculadora” — o HTH Clarifica Maxfloc não aparecia nem como opção na Calculadora.

**Causa raiz:** a migração (`migrateProducts()`) só atualizava os produtos que já existiam no `localStorage` salvo — nunca acrescentava produtos novos do `PROD_DEFS`. Quem já usava o site desde a v1.4 tinha um estado salvo com 7 produtos, então o Maxfloc (8º produto, incluído na v1.5) nunca entrava em `S.products`. Como o seletor da calculadora é montado a partir de `S.products`, o Maxfloc nem aparecia como opção. Navegadores novos funcionavam, porque o estado vazio é construído com os 8 produtos.

**Segunda falha:** mesmo com o Maxfloc presente, a calculadora não tinha como escolher a dose floculante — o ramo de dose fixa usava sempre a dose de manutenção (1,5 ml/1.000 L = 645 ml). A dose de 6 ml/1.000 L (2.580 ml) era inalcançável na Calculadora, embora o parâmetro “Turbidez / água turva” existisse.

**Correção:**
1. **Migração genérica:** `migrateProducts()` agora acrescenta qualquer produto do `PROD_DEFS` que falte no estado salvo (com regra HTH e estoque real padrões), sem sobrescrever nenhum dado existente — medições, aplicações, movimentações, estoque digitado e configurações são preservados. A migração é salva no `localStorage` na primeira abertura. Vale para qualquer produto novo no futuro, não só para o Maxfloc. A mesma migração foi aplicada à restauração de backup.
2. **Seletor de condição da água na Calculadora:** quando o produto selecionado tem dose alternativa no rótulo (hoje só o Maxfloc, `altAmount`), aparece um seletor com as duas opções HTH e as quantidades para 430.000 L:
   - Manutenção — água opaca: 1,5 ml/1.000 L = **645 ml** (padrão quando o parâmetro é “Tratamento geral / manutenção”)
   - Água suja — ação floculante (fundo visível): 6 ml/1.000 L = **2.580 ml** (padrão quando o parâmetro é “Turbidez / água turva”)
   
   O resultado mostra a fórmula, a fonte HTH, as instruções, o tempo de espera (1 h) e o aviso: “Água muito suja (fundo não visível): não usar Maxfloc — usar HTH Solução Água Turva.” O Maxfloc também passa a aparecer em Aplicações, Estoque, Configurações e Plano Semanal em navegadores com estado antigo, pois todos leem `S.products`.

**Como verificar num navegador que já usava o site:** abra o site (a migração roda sozinha), vá em **Calculadora**, escolha **HTH Clarifica Maxfloc** no produto — o seletor de condição aparece. Com “Tratamento geral” o cálculo dá 645 ml; com “Turbidez / água turva” dá 2.580 ml. Em **Estoque**, o Maxfloc aparece com 5 L e mínimo de 2,58 L.

## Como usar (ativação)

1. Abra o site e vá em **Configurações**: preencha o nome do responsável.
2. Em **Configurações → Produtos**, confira os dados técnicos HTH e o estoque real já cadastrados. Se algum produto for outro modelo/marca, corrija a **regra de dosagem** (modo, parâmetro, quantidade, unidade, volume de referência em litros, efeito e fonte) e o **tempo de espera**.
3. Sem a regra de dosagem completa, a **Calculadora de Dosagem** bloqueia o cálculo exato e exibe a mensagem de segurança — por desenho, nunca inventa dosagem.
4. Registre a medição em **Medições** — assim que você digita os resultados, o painel **“Recomendação imediata”** já mostra o que jogar na piscina (produto, quantidade, finalidade e instruções). Registre a **Aplicação** (dá baixa automática no estoque) e faça uma **nova medição** antes de liberar o banho. A liberação exige medição de hoje dentro de todas as faixas, água cristalina, sem turbidez/algas/odor forte, sem tempo de espera pendente e sem bloqueio manual.

## Seções

Dashboard · Medições · Calculadora de Dosagem · Plano Semanal · Aplicações · Estoque · Histórico · Checklist · Relatórios · Configurações.

Relatórios exportam CSV e imprimem (PDF pela impressão). Backup exporta/restaura JSON em Relatórios ou Configurações — o plano semanal (edições e marcações de feito da semana) vai junto no backup.

## Recomendação imediata (v1.3)

- Ao digitar pH, cloro, alcalinidade, aparência, algas, turbidez e odor no formulário de **Medições**, o painel **“Recomendação imediata — o que jogar na piscina”** atualiza na hora, antes mesmo de salvar. Depois de salvar, o mesmo resultado aparece como cartão na tela de Medições e no Dashboard, em **“O que aplicar agora”** (com base na última medição).
- Cada condição fora do ideal gera uma linha com: parâmetro + valor medido × ideal, produto, quantidade, finalidade/por quê e instruções/tempo de espera do rótulo.
  - pH < 7,2 → Elevador de pH. pH > 7,6 → aviso: nenhum dos 8 produtos cadastrados baixa o pH — nunca se recomenda elevador de pH com pH alto, e nenhum redutor foi inventado.
  - Cloro livre < 1,0 ppm → Cloro granulado HTH. Cloro > 3,0 ppm → aviso, sem aplicar cloro.
  - Alcalinidade < 80 ppm → Elevador de Alcalinidade. Alcalinidade > 120 ppm → aviso, nenhum dos 8 produtos baixa a alcalinidade.
  - Turbidez em 3 níveis (HTH): água muito turva (fundo **não** visível, aparência “Muito Turva” ou “Leitosa”) → Solução Água Turva 20 ml/1.000 L (8.600 ml); água turva/suja (fundo visível) → HTH Clarifica Maxfloc, ação floculante 6 ml/1.000 L (2.580 ml); água opaca (aparência Turva, sem turbidez confirmada) → Maxfloc manutenção 1,5 ml/1.000 L (645 ml). Ultra Clear **não** é recomendado para o mesmo sintoma — é prevenção semanal (veja Prevenção semanal no Plano).
  - Algas / água verde → Algicida Choque.
  - Odor forte → aviso para verificar cloro/pH e filtração; nenhum produto é prescrito só pelo odor.
  - Tudo dentro do ideal → cartão verde “Nada a aplicar agora”.
- **Quantidade — nunca inventada:** vem só da regra de dosagem do rótulo (Configurações) + valor medido + volume fixo de 430.000 L, pela mesma função usada pelo Plano Semanal e pela Calculadora. Sem a regra, a linha mostra “Cadastrar regra do rótulo” com a mensagem exata de bloqueio.
- Cada linha tem **“Registrar aplicação”** (abre Aplicações com produto e quantidade calculada pré-preenchidos) e **“Ver na calculadora”** (abre a Calculadora com os mesmos valores). Após registrar a aplicação, a recomendação atualiza e a piscina fica bloqueada até nova medição, conforme as 10 regras de liberação.

## Plano Semanal (v1.2)

- **Para que serve cada produto:** Cloro HTH (desinfecção diária), Algicida Manutenção (prevenção de algas), Algicida Choque (choque contra algas/água verde), Elevador de pH (corrige pH baixo), Elevador de Alcalinidade (corrige alcalinidade baixa e estabiliza o pH), Ultra Clear (prevenção semanal de algas + decantação, 10 ml/1.000 L), Solução Água Turva (corretivo para água muito turva, fundo não visível) e HTH Clarifica Maxfloc (clarificante de manutenção semanal, 1,5 ml/1.000 L; floculante 6 ml/1.000 L para água suja com fundo visível).
- **Tabela Seg–Dom:** cada dia mostra tratamento, produto, finalidade/por quê, quantidade e status. A rotina padrão é: medir todos os dias + cloro de manutenção conforme a medição; Algicida Manutenção 1x na semana (sugerido na Quarta, o dia pode ser mudado); no Sábado, revisar estoque, histórico e checklist. Cada dia pode ser editado (tratamento, produto, observações) e o plano pode ser restaurado para o padrão.
- **Somente se necessário (nunca dose fixa semanal):** Algicida Choque (algas/água verde), Elevador de pH (pH < 7,2), Elevador de Alcalinidade (alcalinidade < 80 ppm), Solução Água Turva (água muito turva, fundo não visível) e Clarifica Maxfloc floculante (água turva/suja, fundo visível).
- **Prevenção semanal (1x/semana, tabela própria no Plano):** HTH Clarifica Maxfloc manutenção (645 ml/semana, clarificante) e HTH Ultra Clear (4.300 ml/semana, prevenção de algas + decantação). Não são tratamentos de emergência e nunca são recomendados juntos para o mesmo sintoma.
- **Quantidade — nunca é um número fixo:** ela só é calculada com a regra de dosagem do rótulo cadastrada em Configurações + a última medição. Sem a regra, aparece “Cadastrar regra do rótulo” com a mensagem de bloqueio; sem medição, “Medir antes de calcular”; se o parâmetro já está no ideal, “Não precisa aplicar”. Quando calculada, mostra a quantidade, a unidade, a fórmula e a fonte do rótulo.
- **Por linha:** “Registrar aplicação” abre Aplicações com o produto (e a quantidade calculada, quando houver) já preenchidos; “Marcar como feito” registra a conclusão daquele dia na semana atual — nunca é marcado sozinho pelo horário. O progresso da semana aparece no Dashboard.

## Publicação

- **GitHub:** suba o conteúdo desta pasta (`index.html`, `netlify.toml`, `README.md`) para um repositório.
- **Netlify:** conecte o repositório (ou arraste a pasta em *Deploys*). O `netlify.toml` já define a publicação a partir da raiz, sem comando de build.
- Não há backend, variáveis de ambiente ou serviços pagos.
