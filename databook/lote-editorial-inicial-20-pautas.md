# DataBook — Lote editorial inicial (20 pautas)
**Projeto:** Por Dentro das Máquinas  
**Branch:** feat/premium-rebuild  
**Status geral:** pauta selecionada / pré-aprovação editorial. Nenhum artigo deste lote está tecnicamente aprovado ou publicado.  
**Critério:** temas recorrentes em discussões profissionais e problemas operacionais, combinados com fontes técnicas rastreáveis. A recorrência observada em comunidades não equivale a volume estatístico de buscas.

## Regras editoriais obrigatórias
1. Popularidade define prioridade, nunca comprova uma afirmação técnica.
2. Cada artigo deve identificar aplicação, limites, riscos, condições de processo e fontes.
3. Procedimentos de intervenção devem exigir consulta ao manual do fabricante, análise de risco, bloqueio/etiquetagem e qualificação aplicável.
4. Não copiar normas protegidas. Registrar título, edição, escopo e link oficial; produzir explicação original.
5. Não publicar conteúdo técnico sem revisão humana. Não apresentar valores universais quando dependem de fabricante, modelo, fluido, carga ou condição de operação.
6. Separar fato documentado, hipótese de diagnóstico, recomendação e experiência de comunidade.
7. Não usar exemplos, fotos, TAGs, dados ou procedimentos confidenciais de clientes/instalações.

## Fila editorial — 20 conteúdos

### MECÂNICA INDUSTRIAL

#### M01 — Rolamentos: causas de falha, inspeção e prevenção
- **Intenção de busca:** por que rolamentos falham; como identificar desgaste, contaminação, lubrificação incorreta e montagem inadequada.
- **Escopo:** modos de dano; inspeção visual e operacional; lubrificante e contaminação; montagem/desmontagem conforme fabricante; relação entre vibração, temperatura e ruído.
- **Cuidado técnico:** não diagnosticar a causa apenas pela aparência ou pelo ruído; correlacionar evidências e histórico.
- **Fontes-base:** SKF, análise de danos segundo ISO 15243; SKF, procedimentos de montagem e teste.
- **Status:** pauta pré-selecionada; referências localizadas; revisão técnica pendente.

#### M02 — Bombas centrífugas: diagnóstico de perda de desempenho e falhas
- **Intenção de busca:** bomba não dá vazão/pressão; vibra; aquece; apresenta ruído ou vazamento.
- **Escopo:** condições de sucção e descarga; curva e ponto de operação; vedação; rolamentos; alinhamento; filtros e obstruções; dados necessários antes de desmontar.
- **Cuidado técnico:** não atribuir toda perda de desempenho à bomba; verificar sistema, fluido e condições operacionais.
- **Fontes-base:** U.S. DOE, *Improving Pumping System Performance*; manual específico do fabricante.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### M03 — Alinhamento de eixos e acoplamentos
- **Intenção de busca:** sintomas de desalinhamento; alinhamento a laser; pé manco; causas de desalinhamento recorrente.
- **Escopo:** desalinhamento paralelo/angular; condição de base; tubulação; expansão térmica; tolerâncias do fabricante; verificação pós-serviço.
- **Cuidado técnico:** não publicar tolerâncias genéricas como regra; informar que dependem de rotação, acoplamento, equipamento e fabricante.
- **Fontes-base:** DOE, guia de sistemas de bombeamento; Fluke, causas comuns de vibração.
- **Status:** pauta pré-selecionada; fonte específica de procedimento/tolerâncias ainda necessária.

#### M04 — Lubrificação industrial: seleção, quantidade e contaminação
- **Intenção de busca:** qual graxa usar; excesso ou falta de graxa; intervalo de relubrificação; contaminação do óleo.
- **Escopo:** compatibilidade; viscosidade; espessante; quantidade; método; armazenamento; limpeza; análise de óleo.
- **Cuidado técnico:** intervalos e quantidades devem vir do manual e das condições reais; não misturar graxas sem verificar compatibilidade.
- **Fontes-base:** manuais OEM de rolamentos e equipamentos; manual Grundfos consultado para exemplo de manutenção específica.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### M05 — Cavitação em bombas: sintomas, causas e investigação
- **Intenção de busca:** barulho de pedra na bomba; cavitação; NPSH; danos no impulsor.
- **Escopo:** pressão de vapor; NPSHa/NPSHr; temperatura; perdas na sucção; obstruções; nível do reservatório; consequências e dados de diagnóstico.
- **Cuidado técnico:** não recomendar estrangulamento de válvula como solução universal; avaliar curva, vazão mínima e limites do fabricante.
- **Fontes-base:** Grundfos Brasil, explicação de cavitação; U.S. DOE, guia de desempenho de sistemas de bombeamento.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

### ELÉTRICA INDUSTRIAL

#### E01 — Motor elétrico aquecendo: roteiro de diagnóstico
- **Intenção de busca:** motor esquenta; corrente alta; desarme por sobrecarga; diferença de corrente entre fases.
- **Escopo:** carga mecânica; ventilação; tensão e desequilíbrio; corrente; conexões; rolamentos; ambiente; partida e regime.
- **Cuidado técnico:** medições elétricas e intervenções somente por profissional habilitado e com controles de segurança; comparar com placa e documentação do motor.
- **Fontes-base:** ABB, manual de manutenção e tabela de troubleshooting de motores.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### E02 — Inversor de frequência: como investigar alarmes e falhas
- **Intenção de busca:** inversor em falha; sobrecorrente; sobretensão; subtensão; sobretemperatura; motor não parte.
- **Escopo:** leitura do código e histórico; alimentação; motor/cabos; carga; ventilação; parâmetros; entradas de comando; sequência segura de diagnóstico.
- **Cuidado técnico:** códigos e procedimentos variam por família/modelo; usar manual da versão instalada e não alterar parâmetros de segurança sem autorização.
- **Fontes-base:** manuais oficiais Siemens SINAMICS e fabricante do inversor em questão.
- **Status:** pauta pré-selecionada; manual específico por família ainda necessário.

#### E03 — Inspeção de painéis elétricos e conexões
- **Intenção de busca:** aquecimento de conexão; mau contato; inspeção de painel; checklist elétrico.
- **Escopo:** inspeção visual; sinais de aquecimento; integridade; identificação; limpeza apropriada; torque conforme fabricante; termografia sob procedimento.
- **Cuidado técnico:** não orientar reaperto energizado como prática geral; respeitar NR-10, análise de risco e procedimentos locais.
- **Fontes-base:** regulamentação oficial NR-10; manuais OEM dos componentes; guias de inspeção do fabricante.
- **Status:** pauta pré-selecionada; fontes normativas e procedimentos específicos pendentes.

#### E04 — Termografia elétrica: aplicação, limites e interpretação
- **Intenção de busca:** como fazer termografia; ponto quente em painel; diferença de temperatura; relatório termográfico.
- **Escopo:** emissividade; carga; reflexos; distância; condições ambientais; comparação entre componentes equivalentes; classificação e acompanhamento.
- **Cuidado técnico:** não definir limites universais de temperatura sem norma, fabricante, material, carga e método de medição.
- **Fontes-base:** documentação técnica do fabricante da câmera; normas aplicáveis a confirmar na edição vigente.
- **Status:** pauta pré-selecionada; referências normativas específicas pendentes.

### INSTRUMENTAÇÃO INDUSTRIAL

#### I01 — Calibração de transmissores de pressão
- **Intenção de busca:** como calibrar transmissor; pontos 4, 12 e 20 mA; zero e span; erro de instrumento.
- **Escopo:** identificação e faixa; padrão rastreável; pontos de teste; estabilização; as-found/as-left; ajuste versus calibração; registro.
- **Cuidado técnico:** não ajustar instrumento que já atende ao critério de aceitação; não confundir trim com calibração completa.
- **Fontes-base:** ISA, fundamentos de calibração de transmissores; manual Emerson 4051S.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### I02 — Sinal 4–20 mA: diagnóstico de falhas de loop
- **Intenção de busca:** sinal travado em 4 mA/20 mA; leitura errada; circuito aberto; falha de comunicação.
- **Escopo:** alimentação; polaridade; continuidade; carga/resistência do loop; aterramento/blindagem; barreiras; configuração e diagnóstico HART quando aplicável.
- **Cuidado técnico:** valores de teste e arquitetura dependem do equipamento e do projeto; não fazer pontes ou bypass sem autorização.
- **Fontes-base:** manual Emerson 4051S; documentação do fabricante do sistema de controle.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### I03 — Válvulas de controle: falhas, posicionadores e manutenção
- **Intenção de busca:** válvula não controla; oscilação; stiction; vazamento; posicionador sem resposta.
- **Escopo:** conjunto válvula/atuador/posicionador; sinal de comando; ar de instrumentos; feedback; atrito; dimensionamento e condições de processo.
- **Cuidado técnico:** diagnóstico depende da característica da válvula, fluido, diferencial de pressão e filosofia de controle.
- **Fontes-base:** Emerson Control Valve Handbook; documentação do fabricante do posicionador.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### I04 — Medição industrial de nível e vazão: princípios e falhas comuns
- **Intenção de busca:** transmissor de nível com leitura errada; medidor de vazão sem indicação; diferença entre tecnologias.
- **Escopo:** pressão diferencial, radar, ultrassom, magnético e Coriolis; propriedades do fluido; instalação; diagnóstico e limitações.
- **Cuidado técnico:** não recomendar tecnologia sem conhecer fluido, faixa, processo, instalação e requisitos de segurança.
- **Fontes-base:** manuais técnicos dos fabricantes (Emerson, Endress+Hauser, Siemens ou equivalentes) a selecionar por tecnologia.
- **Status:** pauta pré-selecionada; pesquisa por tecnologia pendente.

### AUTOMAÇÃO INDUSTRIAL

#### A01 — CLP: sequência inicial de diagnóstico de falhas
- **Intenção de busca:** CLP não comunica; máquina não parte; entrada/saída não muda; falha de módulo.
- **Escopo:** alimentação; CPU e diagnóstico; módulos; estados de I/O; permissivos; intertravamentos; rede; programa e histórico.
- **Cuidado técnico:** não forçar saídas nem alterar lógica de segurança para liberar produção.
- **Fontes-base:** manuais oficiais do fabricante do CLP e documentação da arquitetura instalada.
- **Status:** pauta pré-selecionada; família de CLP e fonte OEM a definir.

#### A02 — Sensores indutivos, capacitivos e fotoelétricos
- **Intenção de busca:** sensor não detecta; sinal intermitente; diferença entre sensores; ajuste de distância.
- **Escopo:** princípio de funcionamento; alvo; distância nominal; alinhamento; alimentação; saída PNP/NPN; ambiente e diagnóstico.
- **Cuidado técnico:** confirmar modelo, tipo de saída, tensão e compatibilidade com entrada do controlador.
- **Fontes-base:** catálogos e manuais oficiais de fabricantes como SICK, IFM, Pepperl+Fuchs e Siemens.
- **Status:** pauta pré-selecionada; documentação OEM a selecionar.

#### A03 — Comunicação industrial: diagnóstico de perda de rede
- **Intenção de busca:** falha Profibus/Profinet/EtherNet-IP/Modbus; dispositivo offline; comunicação intermitente.
- **Escopo:** topologia; alimentação; conectores; blindagem; terminação quando aplicável; endereçamento; diagnóstico e logs.
- **Cuidado técnico:** não tratar protocolos diferentes como equivalentes; procedimento deve ser específico da rede.
- **Fontes-base:** guias oficiais de engenharia e troubleshooting dos organismos e fabricantes dos protocolos.
- **Status:** pauta pré-selecionada; referências específicas por protocolo pendentes.

### GESTÃO DA MANUTENÇÃO

#### G01 — Análise de causa raiz: como sair da troca repetitiva de peças
- **Intenção de busca:** como fazer RCA; 5 porquês; Ishikawa; falha repetitiva; plano de ação.
- **Escopo:** definição do problema; evidências; linha do tempo; hipóteses; teste de causa; barreiras; ações corretivas e verificação de eficácia.
- **Cuidado técnico:** evitar concluir causa raiz por opinião ou aplicar ferramenta sem evidência.
- **Fontes-base:** U.S. DOE, critérios de avaliação de manutenção; práticas de confiabilidade e manuais de engenharia.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

#### G02 — MTBF, MTTR e disponibilidade: conceitos e cálculos
- **Intenção de busca:** como calcular MTBF; diferença entre MTTR e MTBF; indicador de disponibilidade.
- **Escopo:** definições; unidade e período; população de ativos; eventos incluídos/excluídos; exemplos numéricos; limitações de comparação.
- **Cuidado técnico:** explicitar a definição operacional de MTTR usada; não comparar indicadores calculados com critérios diferentes.
- **Fontes-base:** SMRP Best Practices, 5ª edição (métricas de manutenção e confiabilidade).
- **Status:** pauta pré-selecionada; conferir edição e licenciamento antes de citar trechos.

#### G03 — Programação semanal de manutenção: capacidade, prioridades e restrições
- **Intenção de busca:** como montar programação semanal; backlog; HH; produtividade; aderência.
- **Escopo:** carteira pronta; prioridade; recursos; materiais; permissões; interfaces; janela operacional; programação e controle de desvios.
- **Cuidado técnico:** adaptar o método ao contrato, criticidade, regras do cliente e sistema de gestão; não expor dados de instalações reais.
- **Fontes-base:** U.S. DOE, boas práticas de O&M; literatura de planejamento e programação a selecionar.
- **Status:** pauta pré-selecionada; fonte específica de planejamento ainda necessária.

#### G04 — Preventiva, preditiva e corretiva: como selecionar a estratégia
- **Intenção de busca:** diferença entre preventiva e preditiva; quando usar manutenção por condição; vale a pena monitorar vibração?
- **Escopo:** consequências de falha; criticidade; detectabilidade; custo; tarefas por condição/tempo; RCM; qualidade dos dados.
- **Cuidado técnico:** monitoramento não substitui fundamentos de manutenção, capacidade de resposta e correção da causa.
- **Fontes-base:** U.S. DOE, Operations and Maintenance Challenges and Solutions; discussões profissionais usadas apenas para identificar dúvidas recorrentes.
- **Status:** pauta pré-selecionada; revisão técnica pendente.

## Sinais de demanda observados em comunidades
Discussões recentes de profissionais abordam falhas repetitivas, rolamentos, vazamentos, sensores, inversores, problemas de operação e o valor real da manutenção preditiva. São sinais qualitativos para orientar pautas, não estatística representativa de todo o setor.
- Reddit / r/IndustrialMaintenance — problemas recorrentes e causa raiz: https://www.reddit.com/r/IndustrialMaintenance/comments/1xhy4ae/whats_something_your_plant_keeps_repairing_that/
- Reddit / r/IndustrialMaintenance — manutenção preditiva e retorno prático: https://www.reddit.com/r/IndustrialMaintenance/comments/1w36qxg/is_predictive_maintenance_actually_worth_it_or_is/
- Reddit / r/IndustrialMaintenance — problemas de troubleshooting: https://www.reddit.com/r/IndustrialMaintenance/comments/1v0tr01/

## Fontes técnicas localizadas para iniciar a produção
- SKF — análise de danos em rolamentos e ISO 15243: https://evolution.skf.com/bearing-damage-analysis-iso-15243-is-here-to-help-you/
- SKF — procedimentos de montagem e teste de rolamentos: https://www.skf.com/in/products/rolling-bearings/principles-of-rolling-bearing-selection/bearing-selection-process/sealing-mounting-and-dismounting/mounting-and-dismounting/test-running
- U.S. Department of Energy — Improving Pumping System Performance: https://www.energy.gov/sites/prod/files/2014/05/f16/pump.pdf
- Grundfos Brasil — o que é cavitação: https://www.grundfos.com/br/support/faq/what-is-cavitation
- ABB — manual com seção de manutenção e troubleshooting de motores: https://library.e.abb.com/public/0522916307304e4284a3332a98e29f8b/MN427_1124_V2.pdf
- Fluke — causas comuns de vibração: https://www.fluke.com/en/learn/blog/vibration/most-common-causes-of-machine-vibration
- Emerson — manual do transmissor 4051S: https://www.emerson.com/en/measurement-instrumentation/catalog/pressure-measurement/4051s-manual
- ISA — fundamentos de calibração de transmissores de pressão: https://www.isa.org/web/acom/article/basics-of-calibrating-pressure-transmitters
- Emerson — Control Valve Handbook: https://stage.www.emerson.com/content/dam/emerson/en/final-control-fctl/isolation-valves/documents/control-valve-handbook-en-3661206.pdf
- U.S. DOE — Operations and Maintenance Challenges and Solutions: https://www.energy.gov/cmei/femp/operations-and-maintenance-challenges-and-solutions
- SMRP — Best Practices, 5th Edition (cópia de referência localizada; verificar acesso/licença da edição oficial antes de reprodução): https://tegnum.edu.pe/wp-content/uploads/2023/09/Standard-SMRP-Best-Practices-Metrics-5ta-Edition-1.pdf

## Próxima etapa de produção
Produzir primeiro M01–M05 como artigos completos, com referências específicas por afirmação, exemplos didáticos originais, checklist de inspeção e perguntas frequentes. Em paralelo, completar a busca de fontes primárias dos outros 15 temas. Submeter cada artigo a revisão técnica individual. Somente após aprovação explícita mudar o status para “aprovado tecnicamente” e liberar publicação.

## Aprovação do lote editorial

- **Status:** aprovado para desenvolvimento editorial.
- **Escopo da aprovação:** seleção e organização das 20 pautas iniciais. Esta aprovação não equivale à aprovação técnica dos artigos finais nem autoriza publicação automática.
- **Próxima etapa:** aprofundar a pesquisa de cada pauta em fontes primárias e confiáveis, registrar referências, versão/data e limitações, e preparar os textos para revisão técnica antes de qualquer publicação.
