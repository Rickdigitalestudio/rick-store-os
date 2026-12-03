# 🏪 RICK STORE OS — Sistema de Operações de Loja

**Estúdio Rick Digital | Gestão da loja Shopee + divulgação no TikTok**

> 🌐 **Online:** https://rickdigitalestudio.github.io/rick-store-os/
> 📦 **Código-fonte:** https://github.com/Rickdigitalestudio/rick-store-os

Plataforma local que centraliza os agentes especializados, as ferramentas de operação e os links oficiais da sua loja — com **aprovação humana em toda ação que afeta vendas ou dinheiro**.

> 🔐 **Privacidade ao compartilhar:** cada pessoa que abre o link usa **os próprios dados no próprio navegador** (senha local, métricas, fila de aprovações). Nada de um usuário vê os dados de outro — e nada é enviado para servidores.

---

## ▶️ Como abrir

**Opção 1 — online (recomendada para compartilhar):** acesse
**https://rickdigitalestudio.github.io/rick-store-os/** e crie sua senha local.

**Opção 2 — local, no computador:**
1. Abra a pasta `rick-store-os`.
2. Dê **duplo clique em `index.html`** (abre em Chrome, Edge ou Firefox — sem instalar nada, sem servidor).
3. No primeiro acesso, crie uma **senha local** (protege o painel neste navegador).
4. Pronto: sidebar com todos os módulos em 1 clique.

> 💾 **Onde os dados ficam salvos:** no armazenamento local do seu navegador, neste computador. **Não sobem para lugar nenhum.** Use *⚙️ Configurações → 📤 Exportar dados* para fazer backup em JSON e *📥 Importar dados* para restaurar.
>
> ⚠️ Se você abrir o arquivo dentro de um **visualizador integrado** (aba de projeto/preview), o armazenamento pode ser temporário — abra o arquivo direto no navegador para uso normal.

---

## 🗂️ Estrutura

```
rick-store-os/
├── index.html                    ← aplicação completa (interface + lógica)
├── README.md                     ← este arquivo
└── documentos/
    ├── agentes-prompts.md        ← prompts prontos dos 6 agentes (copiar/colar na IA)
    ├── equipe-24h-prompt.md      ← prompt da "Equipe 24h" completo (reuniões, ideias, afiliados)
    ├── catalogo-100-produtos.md  ← 102 produtos com título pronto, preço, margem e ideia de post
    ├── banco-de-posts.md         ← 24 posts prontos (gancho + texto + hashtags) para qualquer produto
    ├── kit-divulgacao.md         ← legendas para Instagram, TikTok e WhatsApp + checklist
    ├── post-divulgacao.jpg       ← imagem de divulgação pronta para postar
    ├── post-divulgacao.html      ← fonte editável da imagem (abra e tire novo print)
    ├── planilha-precificacao.csv ← precificação com fórmulas (abre no Excel/LibreOffice)
    ├── checklist-diario.csv      ← rotina diária da loja
    ├── calendario-postagens.csv  ← 21 roteiros da semana (TikTok)
    ├── modelo-api-credenciais.txt ← modelo do arquivo de chaves de API (preencher no seu PC, nunca no app)
    ├── modelos-5-produtos.md     ← títulos + descrições honestas dos 5 primeiros produtos
    └── guia-shopee-passo-a-passo.md ← como configurar tudo dentro da Shopee
```

> 📄 **Sobre os CSVs:** usam **ponto e vírgula (`;`)** como separador (padrão do Excel/LibreOffice em português). Ao abrir, se o seu programa perguntar, escolha **"ponto e vírgula"**. Na planilha de precificação, as colunas *Custo total*, *Preço final*, *Lucro líquido* e *Diferença vs mercado* já vêm com fórmula — é só trocar custos e percentuais nas colunas A–H.

---

## 🔄 Como atualizar o site publicado

Após qualquer alteração nos arquivos, dentro da pasta `rick-store-os`:

```bash
git add -A
git commit -m "descreva a mudança"
git push
```

O GitHub Pages reconstrói o site sozinho em **~1 minuto** e o endereço https://rickdigitalestudio.github.io/rick-store-os/ já mostra a versão nova.

### Domínio próprio (opcional)
O endereço acima é **gratuito e permanente**. Se um dia quiser um endereço próprio (ex.: `rickstoreos.com.br`), basta **comprar o domínio** (pagamento à parte, ~R$ 30–40/ano) e conectá-lo em **Settings → Pages → Custom domain** do repositório — a conexão com o GitHub continua gratuita.

---

## 📦 Módulos do aplicativo

| Módulo | O que faz | Precisa de aprovação? |
| --- | --- | --- |
| 🏠 **Painel geral** | Vendas, faturamento, avaliação, TikTok, afiliados + **painel consolidado dos 3 canais** (Shopee · TikTok · TikTok Ads) com origem e período de cada número + **alerta da rotina semanal** (segunda a sexta) | — |
| 🤖 **Agentes** | 6 agentes (inclui o **Agente 6 — Controlador Mestre**) com painel de controle, regras e horários | ✅ Sim, antes de publicar/gastar |
| ✅ **Aprovações** | Fila única: ✅ APROVAR · ⚠️ REVISAR · ❌ REJEITAR — com tag **"PENDENTE — Plantão desligado"** quando o plantão está em espera | é ela mesma |
| ⚡ **Plantão automático** | Botão **LIGAR / DESLIGAR** no topo: ligado = agentes seguem a rotina semanal e compartilham dados; desligado = modo espera, nada executa sem aprovação. Inclui **status da equipe (6 agentes)**, rotina semanal automática, caixa de mensagens entre agentes, **verificação a cada 6h pelo Agente 6 (Controlador Mestre)** e **histórico de tudo que foi feito** | 💰 dinheiro/preço/comissão sempre passa pela fila |
| 🕐 **Reuniões** | Plantão 24h: manhã 08h, meio-dia 14h, encerramento 20h, semanal sexta 21h — gera o prompt pronto com as suas configurações e guarda o histórico | — |
| 💲 **Precificação** | Calcula preço final a partir dos custos + compara com o mercado | — |
| 📅 **Calendário** | Semana de vídeos: roteiro → aprovação → **publicado** → views, cliques, vendas e comissão por vídeo (cadeia completa) | ✅ Aprovar para gravar |
| 💡 **Ideias de postagem** | 60+ ideias em 6 categorias + sorteio + roteiro padrão + **destaque dos produtos afiliados em alta** | — |
| 🔥 **Produtos virais** | Referência de produtos em alta + **vínculo com o desempenho dos afiliados** (A/B/C) e ordenação por desempenho | — |
| 🤝 **Afiliados** | **Aba Shopee:** classificação A/B/C + **importação por cópia** do painel oficial (cliques/vendas/comissão). **Aba TikTok Ads:** nível Membro 23% / Superior 30%, estimativa de ganhos, cliques, cadastros, cupons e receita separada por canal | ✅ Alterar comissão |
| 📦 **Compartilhar produtos** | Cadastre produto (nome, preço, link Shopee, afiliado, vídeo TikTok, hashtags, descrição) e o app gera o **cartão no formato padrão** pronto para copiar + **coletânea em tabela** com 1 clique. Inclui o **prompt do Agente de Postagem** (prepara enquanto você dorme) e o guia de **agendamento no TikTok + respostas automáticas da Shopee** (ferramentas oficiais) | — |
| 💬 **Respostas prontas** | Respostas de atendimento prontas para copiar; problemas sérios vão para a fila | ✅ Troca/reembolso |
| 📋 **Checklist** | Rotina por horário e responsável | — |
| 📈 **Relatórios** | Diários, semanais, mensais + **relatório unificado** (comissões Shopee + TikTok Ads, ROI geral e resultados dos vídeos publicados) | ❌ apenas visualização |
| 🔗 **Integrações** | Links **oficiais** da Shopee, TikTok e TikTok Ads (comissões até 30%) — a plataforma **não** faz login | — |
| 🔐 **Gestão de APIs** | Onde pegar cada credencial (Shopee Vendedor · Shopee Afiliado · TikTok), prazos de aprovação, **status por API** (não solicitado → solicitado → aprovado), **checklist de solicitação** com progresso, o que cada API faz/não faz, rotina de segurança e **gerador do arquivo "API_CREDENCIAIS.txt"** para preencher no seu computador — **as chaves nunca passam pelo navegador** | — |
| ⚙️ **Configurações** | Dados da loja, senha local, permissões, exportar/importar | — |

### 🔁 Como funciona a "sincronização" (sem credenciais)

Este é um painel **local** — ele não tem acesso às APIs da Shopee nem do TikTok (isso exigiria credenciais e um servidor, o que violaria o princípio de nunca pedir senha). Em vez disso, os dados entram por **cópia estruturada**:

1. Você abre o painel **oficial** pelo botão 🔗 (login feito por você, no site deles);
2. Copia os números (cliques, vendas, comissões, views);
3. Cola no RICK STORE OS — na **importação da aba Shopee** ou nos campos do **TikTok Ads**;
4. O app recalcula classificação A/B/C, receitas, ROI e o relatório unificado na hora.

Todo número exibe **origem e período de referência**, e nenhuma senha ou token trafega pelo app.

### Os 6 agentes

| Agente | Função | Sempre pede aprovação para |
| --- | --- | --- |
| 🛒 Marketplace | Pesquisa produtos, cria títulos, calcula preço | Publicar produto · alterar preço · campanha |
| 📢 Tráfego | Roteiros, Shopee Ads, comissão de afiliados | Novo anúncio · orçamento · comissão |
| 🎨 Design | Descrições honestas, guia de fotos, selos | Publicar qualquer anúncio novo |
| 💬 Atendimento | Respostas prontas, rastreio, pós-venda | Troca · reembolso · reembolso parcial |
| 📈 Relatórios | Diário/semanal, alertas, campeões e fracos | Apenas visualização |
| 🧠 Controlador Mestre | Coordena os outros 5 e confere o sistema a cada 6h (módulo ⚡ Plantão) | Ligar/desligar o plantão é sempre decisão do usuário |

> **Como os agentes funcionam de verdade:** o botão *📝 Gerar relatório* monta o **prompt completo** com as suas configurações — você copia e cola na ferramenta de IA que usa. O RICK STORE OS **não chama IA sozinho e não tem acesso às suas contas**: ele organiza, calcula, aprova e registra.

---

## 🔒 Segurança — princípios não negociáveis

1. **Senhas só nos sites oficiais.** A plataforma nunca pede senha da Shopee ou TikTok. Ela só abre `seller.shopee.com.br`, `affiliate.shopee.com.br` e o perfil do TikTok.
2. **Aprovação humana sempre.** Publicar, gastar ou mexer em preço/comissão passa pela fila de aprovações.
3. **Transparência de dados.** Todo número do painel é inserido por você (*Editar números*) e toda conta mostra a fórmula/premissa usada.
4. **Honestidade nos anúncios.** Nenhum agente inventa especificação: o texto usa `[CONFIRMAR COM FORNECEDOR]` até você validar.
5. **Sem promessa milagrosa.** Nenhum lugar nesta plataforma promete vendas, lucro ou riqueza rápida — os textos falam em rotina, consistência e revisão.

---

## 🚀 Primeira semana sugerida

1. **Dia 1** — Conta Shopee (verificação leva 1–3 dias) + perfil TikTok + criar senha do painel.
2. **Dia 2** — Configurar Agente 1 e rodar a precificação dos 5 produtos.
3. **Dia 3** — Agente 2: horários, orçamento R$ 10/dia, calendário da semana.
4. **Dia 4** — Agente 3: descrições e fotos dos 5 produtos.
5. **Dia 5** — Agentes 4 e 5: atendimento e relatório semanal.
6. **Dia 6** — Montar rotina (checklist) e publicar o primeiro vídeo.
7. **Dia 7** — Revisão geral e lançamento: **1 produto por hora**.

> ⚠️ **Esta é uma ferramenta de apoio. Sempre revise e aprove as informações antes de publicar ou vender. Resultados dependem do seu trabalho e dedicação.**
