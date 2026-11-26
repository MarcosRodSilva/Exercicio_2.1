# C — Mapa de Atores: atendimento do Seguro-Desemprego pela URA da CAIXA (`0800 726 0207`)

**Exercício 2.1 — IDP** · **Perspectiva:** gestor da CAIXA responsável pela avaliação do serviço
**Base documental principal:** `B_relatorio_assistente_v3.md` (corte em 25/11/2026)
**Decisões:** 15 rodadas registradas em `C_grill_transcript.md` (citadas como R1 a R15)
**Natureza:** retrato preliminar para gestão, sujeito a validação interna

---

## 1. Contextualização, objetivo e delimitação

### 1.1 Contexto

O Seguro-Desemprego é custeado pelo Fundo de Amparo ao Trabalhador. A CAIXA opera o pagamento sob o Termo de Contrato nº 07/2026, firmado com o MTE. O Termo de Referência (TR) atribui à CAIXA o atendimento aos beneficiários com benefícios bloqueados (TR 5.3.23.5). A árvore da URA, o Instrumento de Medição de Resultado (IMR, Anexo V) e as métricas do atendimento não são públicos.

### 1.2 Objetivo (R1)

Mostrar quem influencia a experiência do cidadão no `0800 726 0207`, onde a jornada pode quebrar e o que a CAIXA controla ou não.

### 1.3 Delimitação (R2, R9)

| Item | Tratamento |
|---|---|
| **Início** | O Cidadão Beneficiário liga para o `0800 726 0207` com dúvida ou problema sobre parcela já requerida |
| **Fim** | Resolução, desistência ou encaminhamento |
| **Destinos de saída** | Central `158` e unidades do MTE, SAC CAIXA (`0800 726 0101`) e Ouvidoria CAIXA, sem jornada própria |
| **Origem de dados** | Requerimento, habilitação e informações de Empregadores, MTE e DATAPREV |
| **Referência da jornada** | Trabalhador formal, sem presumir predominância estatística |
| **Retrato** | Situação documentada até 25/11/2026 |

---

## 2. Legenda de evidências

| Marca | Significado | Linha no diagrama |
|---|---|---|
| **[F]** | Fato comprovado, conforme o v3 | Cheia (`───`) |
| **[I]** | Inferência ou proposta analítica, inclusive decisão gerencial da sessão | Tracejada longa |
| **[L]** | Lacuna documental: não se sabe se existe nem como funciona | Pontilhada curta |

- Nós com borda pontilhada indicam atores cuja existência ou atuação neste atendimento não está documentada.
- Se o visualizador não diferenciar tracejado de pontilhado, valem os rótulos.
- Uma decisão da sessão não transforma inferência em fato.
- **[L]** não significa que a relação não exista.

---

## 3. Diagrama do mapa de atores (R10, R12)

O diagrama mostra apenas as relações principais. O detalhe está nas seções 4 a 6.

```mermaid
flowchart LR
    subgraph J["Camada 1 - Jornada"]
        CID["Cidadão Beneficiário"]
        URA["URA do 0800 726 0207"]
        ATE["Atendentes humanos"]
        SAC["SAC CAIXA"]
    end

    subgraph OP["Camada 2 - Operação e gestão CAIXA"]
        SUPV["Supervisão operacional"]
        SNB["Superintendência Nacional de Benefícios Sociais"]
        TI["VITEC/DECCI"]
        CEC["VISOL/CECOT"]
        BPO["BPO de teleatendimento - não confirmado"]
    end

    subgraph CI["Camada 3 - Controle interno CAIXA"]
        OUV["Ouvidoria CAIXA"]
        DPO["DPO"]
        JUR["DIJUR"]
        AUD["DIAUD"]
        COA["COAUD"]
    end

    subgraph PD["Camada 4 - Política e dados"]
        MTE["MTE - inclui Central 158 e unidades"]
        DTP["DATAPREV"]
        RFB["Receita Federal"]
        EMP["Empregadores"]
    end

    subgraph RC["Camada 5 - Regulação e controle externo"]
        TCU["TCU"]
        BCB["BCB"]
        ANPD["ANPD"]
        SEN["Senacon/Procons"]
        COD["CODEFAT"]
    end

    CID -->|"[F] liga"| URA
    URA -->|"[F] transfere; regras L"| ATE
    ATE -.->|"[I] informa e encaminha"| CID
    ATE -.->|"[I] saída"| SAC
    CID -->|"[F] contestação de saque em unidade"| MTE
    ATE -.->|"[L] encaminhamento e histórico"| MTE
    TI -.->|"[L] CRÍTICO: parcela e bloqueio"| URA
    TI -.->|"[L] CRÍTICO: parcela e bloqueio"| ATE
    ATE -.->|"[L] casos complexos"| SUPV
    SUPV -.->|"[L] escalonamentos e indicadores"| SNB
    SNB -.->|"[I] demanda mudanças"| TI
    CEC -.->|"[L] contratação"| BPO
    BPO -.->|"[L] opera atendimento"| ATE
    CID -->|"[F] demanda não resolvida"| OUV
    OUV -.->|"[I] recorrências"| SNB
    OUV -.->|"[I] relatórios"| COA
    DPO -.->|"[I] autenticação e dados"| URA
    JUR -.->|"[I] parecer"| SNB
    AUD -.->|"[I] auditoria"| SNB
    EMP -->|"[F] dados trabalhistas"| MTE
    MTE -->|"[F] lotes semanais"| OP
    OP -->|"[F] movimento liquidado diário"| DTP
    RFB -->|"[F] base de CPF"| OP
    DTP -...->|"[L] retorno à CAIXA"| OP
    MTE -.->|"[L] atualização após correção"| OP
    TCU -.->|"[I] contas e contratos"| OP
    BCB -.->|"[I] serviço de pagamento"| OP
    ANPD -.->|"[I] proteção de dados"| OP
    SEN -.->|"[I] reclamações"| OP
    COD -.->|"[I] norma, influência indireta"| OP

    classDef naoConfirmado stroke-dasharray:2 4;
    class SUPV,BPO naoConfirmado;

    linkStyle 2,3,10,14,15,16,17,18,25,26,27,28,29 stroke-dasharray:9 5;
    linkStyle 5,6,7,8,9,11,12,23,24 stroke-dasharray:2 4;
```

---

## 4. Tabelas de atores

### 4.1 Competências, atuação e responsabilidades

"Competência formal" reproduz o que o v3 registra. "Atuação comprovada" refere-se apenas ao atendimento telefônico (R7).

| ID | Ator (tipo) | Competência formal no v3 | Atuação comprovada no atendimento telefônico | Papel ou responsabilidade no mapa | Rodadas |
|---|---|---|---|---|---|
| A01 | **Cidadão Beneficiário** (humano) | Titular do direito (Lei 7.998/1990) | [F] Usuário do canal | Demandar, contestar e escalonar | R2, R9 |
| A02 | **URA do `0800 726 0207`** (tecnológico) | Não se aplica | [F] Disponível 24/7 | Autoatendimento, filtro e roteamento | R3, R11 |
| A03 | **Atendentes humanos** (humano) | [L] Vínculo e atribuições | [F] Atendimento humano em horário limitado (ver 10.2) | Informar com clareza, identificar origem e motivo do bloqueio e encaminhar | R3, R5 |
| A04 | **SAC CAIXA** (institucional) | [F] Canal `0800 726 0101`, 24/7 | [L] Papel nas demandas do Seguro-Desemprego | Destino de saída | R2, R10 |
| A05 | **Supervisão operacional** (humano/organizacional) | [L] Existência e competências | [L] | [I] Monitorar qualidade e escalonar demandas complexas | R3 |
| A06 | **Superintendência Nacional de Benefícios Sociais** (institucional) | Gestão contratual e operacional do pagamento | [L] | [I] Provável gestora do negócio. Responsabilidade final pela resolutividade: [L] | R4 |
| A07 | **VITEC/DECCI** (institucional/tecnológico) | Gestão de TI e canais (sem dispositivo específico no v3) | [L] | [I] Sustentação tecnológica da URA e das informações | R3, R4, R12 |
| A08 | **VISOL/CECOT** (institucional) | Licitações sob a Lei 13.303/2016 e o RLCC | [L] Sem relação comprovada com BPO deste atendimento | Contratação | R8 |
| A09 | **BPO de teleatendimento** (institucional externo) | [F] Subcontratação de atendimento ao público é *admitida* (TR 4.6.1.1) | [L] Existência não confirmada | Eventual operação do atendimento | R3 |
| A10 | **Ouvidoria CAIXA** (institucional) | Trata demandas não resolvidas e Procons | [F] Canal `0800 725 7474`; [L] recorte do Seguro-Desemprego | Segunda instância; [I] devolver recorrências à gestão | R2, R6 |
| A11 | **DPO** (humano/institucional) | Avaliação de LGPD, com áreas jurídicas e de risco | [L] | [I] Avaliar autenticação e uso de dados | R6, R8 |
| A12 | **DIJUR** (institucional) | Avaliação jurídica e de conformidade | [L] Não há registro de parecer pedido ou emitido | [I] Emitir o parecer da RII-01 | R6, R15 |
| A13 | **DIAUD** (institucional) | Controle e auditoria interna | [L] | [I] Auditar o cumprimento contratual | R6 |
| A14 | **COAUD** (governança) | Acompanha relatórios da Ouvidoria | [L] | Supervisão da governança e dos controles, sem competência de aprovação operacional presumida | R6 |
| A15 | **MTE** (institucional externo) | [F] Gestor da política e do contrato; controlador dos dados (TR 5.3.24.2) | [F] Opera a Central `158`; contestação de saque em unidade (TR 5.3.14) | Gerir a política, enviar dados e receber encaminhamentos | R2, R5, R12 |
| A16 | **DATAPREV** (tecnológico externo) | Processamento de elegibilidade e batimentos; [F] recebe arquivo diário (TR 5.3.8.17) | [L] | Processamento de dados | R2, R5, R12 |
| A17 | **Receita Federal** (institucional externo) | [F] Base de CPF usada no batimento | [L] | Origem de dado cadastral | R5, R12 |
| A18 | **Empregadores** (privado) | [F] Dever de prestar informações (Lei 7.998/1990, art. 24) | [L] | Origem de dados trabalhistas | R2, R12 |
| A19 | **TCU** (controle externo) | Auditoria de contas e contratos | [L] A auditoria citada trata do Seguro-Defeso | Controle externo | R7 |
| A20 | **BCB** (regulador) | [F] Regulamentação do serviço de pagamento (TR 5.3.1; Lei 12.865/2013) | [L] | Supervisão | R7 |
| A21 | **ANPD** (fiscalizador) | Proteção de dados pessoais | [L] | Fiscalização | R7 |
| A22 | **Senacon/Procons** (defesa do consumidor) | Fiscalização de consumo; alcance neste atendimento depende de parecer | [L] | Tratamento de reclamações | R7 |
| A23 | **CODEFAT** (colegiado normativo) | [F] Resoluções sobre o benefício (957/2022 e 1.043/2026) | [L] | Influência normativa indireta | R7 |

### 4.2 Poder, influência, interesse e impacto (R11)

**Todos os valores desta tabela são [I].** Poder direto é a capacidade de mudar o que acontece na ligação. Poder indireto é o regulatório ou institucional. Interesse e impacto das falhas são dimensões separadas.

> **Atenção:** a sessão aprovou o critério, as quatro dimensões e um agrupamento geral. Os valores por ator em cada dimensão foram derivados desse agrupamento na redação e **não foram validados individualmente**. DIJUR e VISOL/CECOT, antes agrupados como "alto poder", aparecem com poder direto baixo e indireto alto.

| ID | Ator | Poder direto | Poder indireto | Interesse | Impacto das falhas sobre o ator | Confiança | Limitação |
|---|---|---|---|---|---|---|---|
| A01 | Cidadão Beneficiário | Baixo | Baixo | Alto: receber e entender | **Alto**, possivelmente o maior | Média | Sem volumetria ou medida de prejuízo |
| A02 | URA | **Alto** | Não se aplica | Não se aplica | Não se aplica | Média | Árvore não publicada |
| A03 | Atendentes humanos | Baixo | Baixo | Alto: resolver com informação | Alto | Baixa | Vínculo e autonomia desconhecidos |
| A04 | SAC CAIXA | Baixo | Baixo | Encaminhamento adequado | Baixo | Baixa | Fluxo com o `0800 726 0207` desconhecido |
| A05 | Supervisão operacional | Médio | Baixo | Qualidade e escalonamento | Médio | Baixa | Existência não documentada |
| A06 | Superintendência | **Alto** | Alto | Alto: operação regular | Médio | Média | Alçada sobre a URA não documentada |
| A07 | VITEC/DECCI | **Alto** | Médio | Alto: estabilidade dos sistemas | Médio | Baixa a média | Divisão de competências não documentada |
| A08 | VISOL/CECOT | Baixo | Alto | Contratação regular | Baixo | Baixa | Sem vínculo comprovado com este atendimento |
| A09 | BPO | Médio | Baixo | Cumprir o contrato | Baixo | Baixa | Existência não confirmada |
| A10 | Ouvidoria CAIXA | Médio | Médio | Recorrências e solução | Médio | Baixa | Sem recorte do Seguro-Desemprego |
| A11 | DPO | Médio | Médio | Proteção de dados | Baixo | Baixa | Atuação específica desconhecida |
| A12 | DIJUR | Baixo | Alto | Conformidade jurídica | Baixo | Baixa | Parecer não registrado |
| A13 | DIAUD | Médio | Médio | Controle e cumprimento | Baixo | Baixa | Auditoria da URA desconhecida |
| A14 | COAUD | Baixo | Médio | Governança e controles | Baixo | Baixa | Acompanhamento específico desconhecido |
| A15 | MTE | **Alto** | Alto | Alto: integridade do pagamento e proteção ao trabalhador | Médio | Média | Protocolo com a CAIXA desconhecido |
| A16 | DATAPREV | Médio | Alto | Confiabilidade dos dados | Baixo | Baixa | Retorno à CAIXA não descrito |
| A17 | Receita Federal | Baixo | Baixo | Qualidade cadastral | Baixo | Baixa | Efeito na ligação não medido |
| A18 | Empregadores | Baixo | Baixo | Cumprir o dever de informar | Baixo | Baixa | Efeito na ligação não medido |
| A19 | TCU | Baixo | Alto | Legalidade e eficiência do gasto | Baixo | Baixa | Sem ato específico sobre a URA no v3 |
| A20 | BCB | Baixo | Alto | Regularidade do serviço de pagamento | Baixo | Baixa | Alcance sobre a ligação não demonstrado |
| A21 | ANPD | Baixo | Alto | Direitos do titular de dados | Baixo | Baixa | Sem ato específico no v3 |
| A22 | Senacon/Procons | Baixo | Médio | Proteção do usuário | Baixo | Baixa | Aplicação depende de parecer |
| A23 | CODEFAT | Baixo | Médio | Sustentabilidade do FAT e direitos | Baixo | Baixa | Sem regra sobre o atendimento telefônico no v3 |

### 4.3 Dependências e fluxos de informação

| ID | Ator | Depende de | Recebe | Envia | Evidência dos fluxos |
|---|---|---|---|---|---|
| A01 | Cidadão Beneficiário | Canal acessível e informação correta | Situação e orientação | Demanda e dados de identificação | Ligação [F]; conteúdo [L] |
| A02 | URA | VITEC/DECCI e dados atualizados | Dados do cidadão; situação da parcela | Informação e roteamento | [L] |
| A03 | Atendentes humanos | URA, sistemas e protocolos | Chamada; situação e motivo do bloqueio | Orientação, encaminhamento, escalonamento | [L] |
| A04 | SAC CAIXA | Encaminhamento ou procura direta | Demandas | Respostas | [L] |
| A05 | Supervisão operacional | Registros do atendimento | Casos complexos | Indicadores e escalonamentos | [L] |
| A06 | Superintendência | MTE, VITEC/DECCI | Lotes (unidade receptora [I]); recorrências [I] | Regras e demandas de mudança | [I]/[L] |
| A07 | VITEC/DECCI | Dados das origens | Demandas de mudança | Situação para URA e atendentes | [L] |
| A08 | VISOL/CECOT | Demanda da área de negócio | Requisitos | Contratações | [L] |
| A09 | BPO | Contrato e sistemas da CAIXA | Roteiros e dados | Atendimentos | [L] |
| A10 | Ouvidoria CAIXA | Respostas das áreas gestoras | Reclamações | Recorrências [I]; relatórios | Canal [F]; retorno [I] |
| A11 | DPO | Informação das áreas | Desenho de autenticação | Orientação | [I] |
| A12 | DIJUR | Pedido de parecer | Fatos e contrato | Parecer | [I] |
| A13 | DIAUD | Acesso a registros | Evidências | Recomendações | [I] |
| A14 | COAUD | Relatórios | Relatórios da Ouvidoria | Supervisão | [I] |
| A15 | MTE | Empregadores, DATAPREV e prestação de contas da CAIXA | Dados trabalhistas; arquivos de retorno | Lotes semanais; decisões sobre a política | Lotes [F]; atualização após correção [L] |
| A16 | DATAPREV | Qualidade das bases | Arquivo diário [F] | Retorno à CAIXA | Retorno [L] |
| A17 | Receita Federal | Cadastro próprio | Não descrito | Base de CPF | [F] |
| A18 | Empregadores | Sistemas de folha e eSocial | Exigências | Informações trabalhistas | [F] |
| A19 | TCU | Evidências | Informações requisitadas | Determinações | [L] neste atendimento |
| A20 | BCB | Informações da instituição | Informações regulatórias | Normas | [L] neste atendimento |
| A21 | ANPD | Reclamações e informações | Informações | Orientações e sanções | [L] neste atendimento |
| A22 | Senacon/Procons | Reclamações | Reclamações | Notificações | [L] neste atendimento |
| A23 | CODEFAT | Estudos do MTE | Propostas | Resoluções | Resoluções [F] |

---

## 5. Fluxos e ciclo da informação (R12)

### 5.1 Fluxos principais

| # | Fluxo | Evidência |
|---|---|---|
| 1 | Empregadores → MTE: dados trabalhistas | Dever [F]; efeito na ligação [I] |
| 2 | MTE → CAIXA: lotes semanais | [F]; unidade receptora [I] |
| 3 | CAIXA → DATAPREV: movimento diário liquidado | [F] TR 5.3.8.17 |
| 4 | Receita Federal → CAIXA: base de CPF | [F] |
| **5** | **VITEC/DECCI → URA e Atendentes humanos: situação da parcela e do bloqueio** | **[L] — dependência crítica** |
| 6 | Cidadão Beneficiário ↔ URA ↔ Atendentes humanos | [F]; regras de transferência [L] |
| 7 | Atendentes humanos → Supervisão operacional → Superintendência | [L] |
| 8 | Ouvidoria CAIXA → Superintendência: recorrências | [I] |
| 9 | CAIXA ↔ MTE: encaminhamento do cidadão, informações e histórico | [L] |
| 10 | Instituição que corrige → URA e Atendentes: atualização e intervalo | [L] |

### 5.2 Quem faz o quê com cada informação

Atribuições são **[I]** quando não houver marca [F]. **[L]** indica que o responsável não é conhecido.

| Informação | Produz | Processa | Transmite | Recebe | Atualiza | Utiliza |
|---|---|---|---|---|---|---|
| Dados trabalhistas | Empregadores [F] | DATAPREV | [L] | MTE [F] | Empregadores (retificação) | MTE |
| Lote de pagamento | MTE [F] | [L] | MTE [F] | CAIXA [F] | [L] | Superintendência, URA, Atendentes |
| Movimento liquidado | CAIXA [F] | [L] | CAIXA [F] | DATAPREV [F] | [L] | [L] |
| Validação de CPF | Receita Federal [F] | [L] | [L] | CAIXA [F] | Receita Federal | [L] |
| Bloqueio preventivo | CAIXA [F] | [L] | VITEC/DECCI [L] | URA, Atendentes [L] | CAIXA (unidade [L]) | Atendentes, Cidadão |
| Restrição externa | MTE ou outra instituição | DATAPREV | [L] | CAIXA [L] | Instituição responsável | Atendentes, Cidadão |
| Histórico do atendimento | URA, Atendentes | [L] | [L] | MTE [L] | [L] | Atendentes, MTE |

**Qualidade da informação:** completude, correção e tempestividade devem ser verificadas em cada linha. Nenhuma das três está medida no v3.

### 5.3 Bloqueios por origem (R5)

| Origem | Quem decide | Dever da CAIXA | Evidência |
|---|---|---|---|
| Preventivo da própria CAIXA | CAIXA; unidade [L] | Bloquear e atender o beneficiário | [F] TR 5.3.23.1 e 5.3.23.5 |
| Outra instituição | MTE ou outra responsável [I] | Informar com clareza e encaminhar, mesmo sem competência para solucionar | [I], decisão gerencial |

A disponibilidade do motivo do bloqueio aos atendentes e os protocolos de encaminhamento são **[L]**.

---

## 6. Conflitos de interesses (R5, R8)

"Comprovado" refere-se à existência documental da tensão. **Nenhum conflito tem prejuízo efetivo comprovado.**

| ID | Conflito | Atores | Classificação | Evidência e limite | Rodada |
|---|---|---|---|---|---|
| C1 | Expectativa de resolução do cidadão × limites de atuação da CAIXA | Cidadão Beneficiário, Atendentes humanos, MTE, demais origens | **Potencial** | Há restrições decididas fora da CAIXA [I]; frequência desconhecida | R5 |
| C2 | Finalidade dos dados: oferta de produtos (cl. 10.3) × operação do pagamento (TR 5.3.24.2) | CAIXA, MTE, DPO, ANPD | **Tensão documental comprovada**; efeito potencial | Textos [F]; avaliação da tensão com confiança média | R8 |
| C3 | Custo × qualidade do atendimento (R$ 2,25 por parcela, item único) | Superintendência, MTE, BPO, VISOL/CECOT | **Potencial** | Remuneração [F]; pressão de custo com confiança baixa a média | R8 |
| C4 | Segurança e prevenção a fraudes × acessibilidade e facilidade de atendimento | URA, Atendentes humanos, VITEC/DECCI, DPO, Cidadão Beneficiário | **Potencial** | Autenticação pode criar barreira; sem medição | R8 |

---

## 7. Acessibilidade como dimensão transversal (R9)

| Condição | Como pode ampliar o impacto | Evidência |
|---|---|---|
| Pessoas idosas | Dificuldade de navegação e autenticação | Prioridade legal [F]; dificuldade na URA [I]; efetividade [L] |
| Pessoas com deficiência | Barreira comunicacional | Canais divulgados em páginas específicas [F]; `0800 726 2492` omitido do texto da página geral [F]; Libras e navegabilidade [L] |
| Baixa alfabetização digital | Dificuldade em usar canais alternativos | [I] |
| Acesso limitado à internet | Maior dependência do telefone | [I] |
| Dificuldades socioeconômicas | Custo de ligações e deslocamentos; atraso mais grave | Cobrança local do `158` no celular [F]; efeito [I] |

Falhas de atendimento, encaminhamentos sucessivos e falta de resolução **podem** pesar mais sobre esses grupos [I]. Não há dados que permitam generalizar.

**Variações de perfil:** trabalhador doméstico, trabalhador resgatado e pescador artesanal entram apenas onde mudam regras ou caminhos. O caso do pescador envolve outros atores, como o MPA, não incluídos no mapa. Para o resgatado, há divergência sobre a data de corte das seis parcelas (02/06 ou 02/07/2026).

---

## 8. Pontos críticos da jornada (R14)

### 8.1 Identificação

Todas as rupturas e consequências são **potenciais [I]**. O v3 não comprova frequência nem gravidade.

| Ponto | Ruptura possível | Atores | Responsabilidades propostas | Consequência potencial | Informação para confirmar |
|---|---|---|---|---|---|
| P1 Escolha do canal | Não saber qual número usar | Cidadão, Superintendência, MTE | Orientar sobre canais | Ligação errada, demora | Ligações por motivo; transferências entre canais |
| **P2 Navegação e autenticação (prioritário)** | Barreira ou abandono | Cidadão, URA, VITEC/DECCI, DPO | Desenhar fluxo acessível e seguro | Demanda nem chega à análise | Árvore, abandono, falhas de autenticação |
| P3 Transferência ao humano | Espera, queda ou horário sem atendimento | Atendentes, Supervisão, BPO | Dimensionar e monitorar | Desistência, nova ligação | Espera, quedas, volume por horário |
| **P4 Informação sobre parcela ou bloqueio (prioritário)** | Informação ausente, errada ou desatualizada | URA, Atendentes, VITEC/DECCI, Superintendência, DATAPREV, MTE | Disponibilizar origem, motivo e orientação | Demanda não resolvida | Campos visíveis ao atendente; avaliação amostral |
| **P5 Encaminhamento (prioritário)** | Perda de histórico, repetição, retorno à CAIXA | Cidadão, Atendentes, Superintendência, MTE | Informar destino e transmitir o necessário | Encaminhamentos sucessivos | Protocolo CAIXA–MTE; reincidência |
| P6 Depois da correção | Solução ainda não aparece | MTE, DATAPREV, VITEC/DECCI | Atualizar e informar prazo | Nova ligação, desconfiança | Intervalo entre correção e exibição |

### 8.2 Avaliação gerencial preliminar pelos quatro critérios

Os critérios e as prioridades foram decididos em R14. **As notas são proposta de redação, não validada individualmente.**

| Ponto | Impacto sobre o cidadão | Comprometimento da resolutividade | Intervenção direta da CAIXA | Dependência de terceiros | Prioridade |
|---|---|---|---|---|---|
| P1 | Médio | Médio | Média | Média | Demais |
| **P2** | Alto | Alto | Alta | Baixa | **Prioritário** |
| P3 | Médio | Alto | Alta | Baixa a média (BPO) | Demais |
| **P4** | Alto | Alto | Média a alta | Média a alta | **Prioritário** |
| **P5** | Alto | Alto | Média | Alta | **Prioritário** |
| P6 | Alto | Alto | Baixa a média | Alta | Demais |

---

## 9. Indicadores propostos (R13)

São **instrumentos propostos**. Não se presume que existam, nem que os responsáveis citados tenham essa competência. **A resolutividade tem prioridade.** Atendimento realizado não equivale a demanda solucionada, e indicadores de produtividade não devem ser lidos isoladamente como qualidade.

Responsáveis **potenciais [I]**. O validador independente é uma hipótese a decidir: hoje **não há informação** sobre quem monitora e valida esses indicadores de forma independente (R6).

| Dimensão | Indicador | Produção | Utilização | Monitoramento | Validação independente |
|---|---|---|---|---|---|
| **Resolutividade (prioritária)** | Resolução no primeiro contato | Supervisão | Superintendência | Supervisão | DIAUD |
| **Resolutividade** | % resolvidas e não resolvidas, por motivo e instituição responsável | Supervisão | Superintendência, MTE | Supervisão | DIAUD |
| **Resolutividade** | Ligações repetidas pelo mesmo motivo | VITEC/DECCI | Superintendência | Supervisão | DIAUD |
| **Resolutividade** | % de reincidência após encaminhamento a outras instituições | VITEC/DECCI | Superintendência, MTE | Supervisão | DIAUD |
| **Resolutividade** | Encaminhamentos por motivo e destino | Supervisão | Superintendência | Supervisão | DIAUD |
| **Resolutividade** | Tempo até a informação corrigida aparecer na URA | VITEC/DECCI | Superintendência, MTE, DATAPREV | VITEC/DECCI | DIAUD |
| Qualidade | % de atendimentos com informação incompleta, incorreta ou desatualizada (amostral) | Supervisão | Superintendência | Supervisão | DIAUD |
| Qualidade | Recorrências na Ouvidoria; satisfação | Ouvidoria | Superintendência, COAUD | Ouvidoria | DIAUD |
| Equidade | Falhas de autenticação e acessibilidade por perfil | VITEC/DECCI | Superintendência, DPO | Supervisão | DIAUD |
| Desempenho | Volume por motivo e faixa horária | VITEC/DECCI | Supervisão | Supervisão | DIAUD |
| Desempenho | Tempo de espera; abandono na URA e na fila; retorno de chamadas caídas | VITEC/DECCI | Supervisão | Supervisão | DIAUD |
| Eficiência econômica | Custo por atendimento | Superintendência | Superintendência | Superintendência | DIAUD |
| Eficiência econômica | Custo por demanda efetivamente resolvida | Superintendência | Superintendência, VISOL/CECOT | Superintendência | DIAUD |

**LGPD:** a coleta e o tratamento de dados pessoais, sobretudo por perfil, devem observar a lei, com orientação do DPO quando pertinente.

**Referências do Decreto nº 13.135/2026, condicionadas ao parecer (RII-01):** 80% das chamadas atendidas em até 20 s; teto de 300 s para as demais; retorno em até 300 s para ligação caída; gravação por pelo menos 90 dias. **Não são tratadas como metas obrigatórias** do `0800 726 0207`.

---

## 10. Priorização das lacunas e capacidade de intervenção (R15)

### 10.1 Matriz

A **prioridade é gerencial, não é ordem cronológica**: as atividades podem ocorrer ao mesmo tempo. Sem prazos, por falta de informação sobre a capacidade das unidades. A articulação com MTE e DATAPREV **começa em paralelo** aos levantamentos internos.

| Nível | Lacuna | Ponto | Capacidade da CAIXA | Responsáveis potenciais |
|---|---|---|---|---|
| **1** | Árvore e autenticação da URA; acessibilidade; abandono e volume por motivo | P2 | **Direta** | VITEC/DECCI, DPO, Supervisão |
| **1** | O que URA e atendentes enxergam sobre bloqueios; unidade que decide o bloqueio preventivo | P4 | **Direta** para dados e bloqueios próprios; **compartilhada** para restrições externas | Superintendência, VITEC/DECCI |
| **1** | Enquadramento normativo do atendimento (Decreto nº 13.135/2026) e finalidade do tratamento de dados | P2, transversal | **Direta** para pedir o parecer | DIJUR, Ouvidoria, DPO |
| **2** | Conteúdo do IMR (Anexo V); responsável final pela resolutividade; divisão de competências; validação independente; contratos de BPO | Transversal | **Direta** | Superintendência, VISOL/CECOT, DIAUD |
| **3** | Encaminhamento e histórico CAIXA–MTE | P5 | **Compartilhada** | Superintendência, MTE |
| **3** | Prazo de atualização após correção em outra instituição | P4, P6 | **Predominantemente dependente de terceiros** | Superintendência, MTE, DATAPREV |

- O parecer deve ser concluído **antes de qualquer mudança estrutural na URA** (R15).
- **Ponto a observar:** P5 é ponto prioritário (R14), mas suas lacunas ficaram no nível 3 (R15). A articulação paralela com o MTE compensa isso apenas em parte. Vale confirmar se é essa a intenção.
- A classificação de capacidade por linha é proposta de redação sobre as três categorias decididas.

### 10.2 Outras lacunas e verificações

- Subordinação da Superintendência no Regimento Interno.
- Existência e competências da Supervisão operacional.
- Participação específica do COAUD neste atendimento.
- Horários do atendimento humano (segunda a sexta, 8h–21h; sábado, 10h–16h): o v3 os apresenta, mas a auditoria v2 os registrava como pendência.
- Data de atualização da página de telefones da CAIXA.
- Data de corte das seis parcelas do trabalhador resgatado.

---

## 11. Rastreabilidade das decisões

### 11.1 Rodadas

| Rodada | Decisão | Onde aparece |
|---|---|---|
| R1 | Finalidade do mapa | 1.2 |
| R2 | Fronteira da jornada, destinos e origens | 1.3, 3 |
| R3 | Atores do atendimento, com Supervisão operacional | 3, 4 |
| R4 | Superintendência como provável gestora; resolutividade como lacuna | 4.1, 10 |
| R5 | Bloqueios por origem; dever de informar; conflito de expectativa | 5.3, 6 |
| R6 | Controle interno e COAUD; validação independente | 4, 9 |
| R7 | Regulação e controle externo, com CODEFAT | 3, 4 |
| R8 | Conflitos e VISOL/CECOT | 6 |
| R9 | Perfis e acessibilidade | 7 |
| R10 | Formato e cinco camadas | 3, 4 |
| R11 | Poder direto e indireto, interesse e impacto | 4.2 |
| R12 | Fluxos, dependência crítica e ciclo da informação | 5 |
| R13 | Indicadores | 9 |
| R14 | Pontos críticos e critérios | 8 |
| R15 | Priorização e capacidade de intervenção | 10 |

### 11.2 Relações do diagrama

| Relação | Evidência | Rodadas |
|---|---|---|
| Cidadão → URA → Atendentes | [F] | R2, R3, R12 |
| Atendentes → Cidadão (informar e encaminhar) | [I] | R5 |
| Atendentes → SAC CAIXA | [I] | R2 |
| Cidadão → MTE (contestação de saque) | [F] | R2, R12 |
| Atendentes → MTE (encaminhamento e histórico) | [L] | R5, R12 |
| VITEC/DECCI → URA e Atendentes | [L] | R5, R12 |
| Atendentes → Supervisão → Superintendência | [L] | R3, R4, R12 |
| Superintendência → VITEC/DECCI | [I] | R4 |
| VISOL/CECOT → BPO → Atendentes | [L] | R3, R8 |
| Cidadão → Ouvidoria | [F] | R2, R6 |
| Ouvidoria → Superintendência | [I] | R6, R12 |
| Ouvidoria → COAUD | [I] | R6, R7 (complemento) |
| DPO → URA | [I] | R6, R8 |
| DIJUR → Superintendência | [I] | R6, R15 |
| DIAUD → Superintendência | [I] | R6 |
| Empregadores → MTE | [F] | R12 |
| MTE → CAIXA (lotes) | [F] | R5, R12 |
| CAIXA → DATAPREV | [F] | R5, R12 |
| Receita Federal → CAIXA | [F] | R5, R12 |
| DATAPREV → CAIXA (retorno) | [L] | R12 |
| MTE → CAIXA (atualização após correção) | [L] | R12 |
| TCU, BCB, ANPD, Senacon/Procons, CODEFAT → CAIXA | [I] | R7 |

No diagrama, as setas que chegam ao bloco "Operação e gestão CAIXA" representam a CAIXA como instituição, quando a unidade específica não é conhecida.

---

## 12. Limitações e validação interna

**Limitações**
1. O dossiê v3, principal base, **não passou por auditoria própria**.
2. Nenhuma fonte externa foi consultada novamente para este mapa, e o texto do contrato não foi relido: os dispositivos são citados conforme o v3.
3. Não há volumetria, tempos de espera, abandono, resolutividade ou custo do atendimento.
4. Poder, interesse, impacto, prioridades e responsáveis potenciais são juízos preliminares.
5. As informações vieram de documentos e das decisões da sessão. Não houve entrevistas nem observação da URA.
6. O v3 afirma de forma genérica que a URA opera sobre dados do ecossistema, mas não descreve a integração. Por isso o fluxo 5 permanece [L].

**A validar internamente**
- Responsável final pela resolutividade e divisão de competências entre Superintendência, VITEC/DECCI e Supervisão.
- Existência de BPO e vínculo dos atendentes.
- Acesso dos atendentes à origem e ao motivo dos bloqueios.
- Protocolo de encaminhamento CAIXA–MTE.
- Valores por ator em 4.2, notas em 8.2 e responsáveis nas seções 9 e 10, que **não foram decididos individualmente na sessão**.
- Enquadramento no Decreto nº 13.135/2026 e finalidade dos dados, por parecer.
