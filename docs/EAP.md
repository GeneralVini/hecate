# EAP — Entrega Completa do HECATE

## 1. Finalidade

Esta EAP organiza a entrega completa do **HECATE — Plataforma Institucional de Governança e Controle de Impressão** em pacotes de trabalho orientados a produto, implantação, qualidade, homologação e operação.

Ela funciona como checklist prático de entrega. Não substitui cronograma, plano formal de projeto ou procedimento técnico detalhado.

A EAP é também a **fonte única de acompanhamento do MVP**. O escopo, as POCs, os critérios de aceite e os itens fora do MVP permanecem consolidados neste documento, evitando duplicação com documentação paralela.

## 2. Objetivo da entrega

Entregar uma solução institucional capaz de centralizar o fluxo de impressão, autenticar usuários do domínio, controlar acesso a filas e impressoras, aplicar cotas P&B/colorida, controlar contratos, exigir liberação deliberada de jobs, manter auditoria, monitorar o stack e permitir implantação padronizada em diferentes OM.

### 2.1. Regra de acompanhamento

- `[ ]` pendente;
- `[x]` concluído e validado.

Um pacote somente deve ser marcado como concluído quando todos os itens aplicáveis e seu critério de conclusão estiverem atendidos.

### 2.2. Quadro geral

Os IDs abaixo são os mesmos das seções existentes. Datas e commits de execução não estão registrados para os pacotes integrais; não foram inferidos de datas Git. Os checklists detalham implementação parcial, não substituem evidência de aceite. MVP, POCs e incremento da seção 5 são recortes desta EAP, sem renumeração ou controle concorrente.

| ID | Início (America/Sao_Paulo) | Fim (America/Sao_Paulo) | Commit da entrega | Evidência / observação | Estado |
| --- | --- | --- | --- | --- | --- |
| 3.1.1 | não registrado | não registrado | não registrado | [Arquitetura e decisões técnicas](#311-arquitetura-e-decisões-técnicas) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.2 | não registrado | não registrado | não registrado | [Identidade visual e experiência do usuário](#312-identidade-visual-e-experiência-do-usuário) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.3 | não registrado | não registrado | não registrado | [Base da aplicação web Yii3](#313-base-da-aplicação-web-yii3) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.4 | não registrado | não registrado | não registrado | [Qualidade, compliance e padrões de código](#314-qualidade-compliance-e-padrões-de-código) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.5 | não registrado | não registrado | não registrado | [Banco de dados HECATE](#315-banco-de-dados-hecate) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.6 | não registrado | não registrado | não registrado | [Samba AD / LDAP](#316-samba-ad--ldap) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.7 | não registrado | não registrado | não registrado | [Catálogo MB](#317-catálogo-mb) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.8 | não registrado | não registrado | não registrado | [Identidade e autenticação](#318-identidade-e-autenticação) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.9 | não registrado | não registrado | não registrado | [SavaPage](#319-savapage) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.10 | não registrado | não registrado | não registrado | [CUPS](#3110-cups) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.11 | não registrado | não registrado | não registrado | [HECATE Agent](#3111-hecate-agent) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.12 | não registrado | não registrado | não registrado | [Cadastro, descoberta e telemetria de impressoras](#3112-cadastro-descoberta-e-telemetria-de-impressoras) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.13 | não registrado | não registrado | não registrado | [Organização e usuários](#3113-organização-e-usuários) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.14 | não registrado | não registrado | não registrado | [Políticas de acesso a impressoras](#3114-políticas-de-acesso-a-impressoras) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.15 | não registrado | não registrado | não registrado | [Cotas P&B e colorida](#3115-cotas-pb-e-colorida) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.16 | não registrado | não registrado | não registrado | [Transferência de cotas](#3116-transferência-de-cotas) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.17 | não registrado | não registrado | não registrado | [Contratos](#3117-contratos) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.18 | não registrado | não registrado | não registrado | [Jobs e liberação segura](#3118-jobs-e-liberação-segura) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.19 | não registrado | não registrado | não registrado | [Monitoramento, diagnóstico e suprimentos](#3119-monitoramento-diagnóstico-e-suprimentos) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.20 | não registrado | não registrado | não registrado | [Segurança e auditoria](#3120-segurança-e-auditoria) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.21 | não registrado | não registrado | não registrado | [Testes e homologação técnica](#3121-testes-e-homologação-técnica) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.22 | não registrado | não registrado | não registrado | [Empacotamento e distribuição](#3122-empacotamento-e-distribuição) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.23 | não registrado | não registrado | não registrado | [Implantação piloto](#3123-implantação-piloto) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.24 | não registrado | não registrado | não registrado | [Documentação operacional](#3124-documentação-operacional) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.25 | não registrado | não registrado | não registrado | [Replicação institucional](#3125-replicação-institucional) | Pendente de aceite integral; itens parciais no checklist |
| 3.1.26 | não registrado | não registrado | não registrado | [Release 1.0](#3126-release-10) | Pendente de aceite integral; itens parciais no checklist |

# 3. Estrutura Analítica do Produto

## 3.1. HECATE — Produto completo

> **Sequência proposta — revisão documental 28/11/2026:** implementação e homologação pendentes; [standby e autorização](../README.md) preservados. Portão inicial (3.1.1): baseline documental aprovada e autorização expressa. Dependência externa: artefato UI versionado e validado pelo OLIMPO, independente de registry. Somente o item de validação/importação do pacote UI de 3.1.22 precede seu consumo em 3.1.3; não exigir conclusão integral de RPM/OCI ou do pacote 3.1.22 antes do frontend. Branding (3.1.2) pode ser planejado após aprovação documental; ativos só após aceite visual e autorização. Tema e shell/login (3.1.2/3.1.3), dashboard e fluxos (3.1.3), testes/evidências (3.1.21) e empacotamento integral (3.1.22) avançam conforme dependências aplicáveis. Nenhuma entrega iniciada ou encerrada por este registro.

### 3.1.1. Arquitetura e decisões técnicas

- [ ] Validar a evolução incremental e simplificações justificadas conforme DECISOES.md, preservando PostgreSQL e os controles existentes.
- [ ] Aprovar baseline documental reconciliada OLIMPO/HECATE antes de qualquer alteração de código, assets ou dependências; autorização expressa de execução mantém-se necessária.

- [ ] Consolidar arquitetura lógica e física.
- [ ] Consolidar responsabilidades de HECATE, SavaPage, CUPS, PostgreSQL, Samba AD, Catálogo MB, Podman, Nexus e `hecate-agent`.
- [ ] Definir fluxo de impressão, autenticação, autorização e liberação.
- [ ] Definir política de retenção de conteúdo e metadados.
- [ ] Definir padrão de implantação por OM.
- [ ] Definir matriz Oracle Linux/PHP/Yii3/PostgreSQL/SavaPage.
- [ ] Manter decisões em `docs/DECISOES.md`.

**Critério de conclusão:** arquitetura e decisões reconciliadas, revisão cruzada aprovada com referência ao commit documental, limites de responsabilidade definidos e autorização de execução registrada; dependências externas e homologações identificadas, sem assumir disponibilidade.

### 3.1.2. Identidade visual e experiência do usuário

- [ ] Homologar Vue 3, Reka UI e Apache ECharts com assets locais.

- [ ] Aplicar identidade HECATE sem nomenclaturas legadas.
- [ ] Aplicar logos, símbolo e favicons.
- [ ] Preservar símbolo canônico OLIMPO, comparar master e gerar logos/favicons apenas após aceite visual; revisar hero 16:9 e background de login, fundo sólido prioritário no dashboard e imagem opcional discreta.
- [ ] Implementar tema alvo e hierarquia de headers, labels e estados conforme a fonte canônica [IDENTIDADE-VISUAL.md](IDENTIDADE-VISUAL.md#4-paleta); padronizar tipografia, tabelas, alertas e estados.
- [ ] Validar WCAG 2.2 AA, teclado, foco, contraste e responsividade com Playwright e revisão manual de zoom/reflow, legibilidade, mensagens e gráficos; registrar evidências e limitações. Figma/Storybook fora do fluxo obrigatório HECATE.

**Critério de conclusão:** símbolo rastreável e derivados aprovados, paleta/headers/labels e footbar DEC-053 conferidos, navegação e telas responsivas verificadas, contraste e revisão manual registrados; aceite visual e técnico explícitos, sem confundir homologação institucional.

### 3.1.3. Base da aplicação web Yii3

- [x] Adotar o template oficial `yiisoft/app` como referência estrutural.
- [x] Usar `src/`, `config/`, `public/`, `assets/`, `tests/` e `yii` conforme o padrão Yii3.
- [x] Configurar autoload PSR-4 pelo Composer.
- [x] Configurar container DI/PSR-11.
- [x] Configurar HTTP com PSR-7/PSR-17.
- [x] Configurar pipeline middleware PSR-15.
- [x] Configurar roteamento explícito.
- [x] Configurar logs e tratamento de exceções.
- [x] Configurar PostgreSQL via `yiisoft/db-pgsql`.
- [x] Implementar dashboard inicial.
- [x] Implementar cadastro e listagem inicial de impressoras.
- [x] Manter CSRF ativo nas operações web mutáveis.
- [ ] Implementar autenticação direta Samba AD via LDAPS.
- [ ] Implementar Yii3 RBAC e autorização contextual.
- [ ] Após aprovação documental e release OLIMPO validada, consumir @olimpo/ui-vue em versão fixada; AdminShell, footbar DEC-053, Vue/Reka DEC-064; manter integração Yii3 em `src/Web/Shared`, sem duplicar componentes.
- [ ] Validar login LDAPS e navegação autorizada por domínio, sidebar recolhível, breadcrumb, dashboard com indicadores acionáveis e ECharts, filtros/paginação no servidor; catálogo /preview/ui somente desenvolvimento, componentes evoluídos sob demanda.
- [ ] Implementar paginação, filtros e pesquisa conforme os módulos crescerem.

**Critério de conclusão:** aplicação Yii3 executável e tipada; login LDAPS, RBAC contextual e acesso direto a rotas testados, shell/footbar e navegação por domínio verificados, dashboard acionável/ECharts com dados autorizados e filtros coerentes, preview restrita ao desenvolvimento e regressão dos fluxos existentes comprovada.

### 3.1.4. Qualidade, compliance e padrões de código

- [x] Adotar PSR-1, PSR-4 e PSR-12.
- [x] Adotar PSR-7, PSR-11, PSR-15 e PSR-17 onde fazem parte da arquitetura Yii3.
- [x] Configurar `composer validate`.
- [x] Configurar ECS/PSR-12 como coding standard e autofix.
- [x] Configurar Rector com regras compatíveis com a versão mínima de PHP.
- [x] Configurar Lefthook para `pre-commit` e `pre-push`.
- [x] Configurar PHPStan.
- [x] Configurar Psalm.
- [x] Configurar PHPUnit.
- [x] Versionar `composer.lock`.
- [x] Configurar scripts Composer `fix`, `lint`, `rector`, `stan`, `psalm`, `test` e `qa`.
- [x] Configurar `make setup`, `make hooks`, `make fix` e `make qa`.
- [x] Configurar GitHub Actions para `composer install`, `composer validate` e `composer qa`.
- [x] Sincronizar `composer.lock` com Rector, ECS e a versão de PHPStan requerida pelo novo baseline. Evidência da revisão de 2026-09-12: `composer validate --no-interaction --no-check-publish` aprovado; lock contém Rector 2.6.6, ECS 13.3.2 e PHPStan 2.2.13. Isso não comprova aprovação do QA/CI.
- [x] Obter pipeline de QA aprovado para o código registrado. **Validação entregue:** [CI 38285236627](https://github.com/GeneralVini/hecate/actions/runs/38285236627), no commit `b6c8d84b9cabc235553be7faa8e0dea8d47c6aa2`, concluiu com sucesso. É evidência do pipeline daquele código, sem homologação de integrações ou piloto.
- [x] Configurar `composer audit --locked` no gate de segurança. Em 14/11/2026, a [CI 43554797161](https://github.com/GeneralVini/hecate/actions/runs/43554797161) passou no QA (9 testes, 26 asserções), mas o audit detectou `PKSA-g499-cm4q-v35y` em `symfony/filesystem` 7.4.18. Correção restrita do lock para 7.4.23; `composer validate` e `composer audit --locked` locais passaram. **Correção validada e entregue:** [CI 43555057907](https://github.com/GeneralVini/hecate/actions/runs/43555057907), commit `388b71376ddbf305abecd19c5e5a67b8cc349ff0`, concluiu com sucesso, incluindo o gate de qualidade e segurança.
- [ ] Configurar checks obrigatórios antes de merge na branch principal.
- [ ] Manter SonarQube opcional/futuro, sem torná-lo requisito do ambiente local.

**Critério de conclusão:** QA reproduzível localmente e no CI, sem redução artificial de regras para aprovar código.

### 3.1.5. Banco de dados HECATE

- [x] Configurar driver PostgreSQL para Yii3.
- [x] Criar migration inicial Yii3.
- [x] Criar tabelas iniciais de divisão, impressora, cota, contrato e auditoria.
- [ ] Executar e validar a migration inicial em PostgreSQL local.
- [ ] Modelar OM, usuários, filas e políticas.
- [ ] Modelar reservas e transferências de cota.
- [ ] Modelar jobs sem armazenar conteúdo documental.
- [ ] Definir índices e constraints de concorrência.
- [ ] Definir backup, restore e teste de restauração.

**Critério de conclusão:** banco íntegro, migrável, auditável e restaurável.

### 3.1.6. Samba AD / LDAP

- [ ] Configurar LDAPS.
- [ ] Usar contas técnicas somente leitura.
- [ ] Consultar usuários, grupos e memberships necessários.
- [ ] Implementar diagnóstico de conectividade.

**Critério de conclusão:** identidade institucional consumida sem modificação do domínio.

### 3.1.7. Catálogo MB

- [ ] Documentar endpoints utilizados.
- [ ] Integrar API REST.
- [ ] Consultar dados funcionais e divisão.
- [ ] Implementar cache e timestamp de sincronização.
- [ ] Permitir exceção operacional local controlada e auditada para decisões do HECATE, sem editar o snapshot institucional.

**Critério de conclusão:** lotação funcional determinada de forma auditável.

### 3.1.8. Identidade e autenticação

- [ ] Homologar adapter LDAP (LdapRecord Core candidato), autenticação direta e sincronização por cron/Yii3 Console.
- [ ] Validar usuários, grupos, hierarquia, revogação e falhas parciais.
- [ ] Validar Yii3 RBAC, escopo e sessões em arquivos PHP.
- [ ] Retirar Keycloak definitivamente somente após homologação.
- [ ] Implementar login, logout e renovação/expiração de sessão.
- [ ] Implementar e validar MFA opcional com biblioteca consolidada.

**Critério de conclusão:** autenticação institucional integrada e administrável.

### 3.1.9. SavaPage

- [ ] Homologar integração suportada para accounting e release.
- [ ] Mapear usuários e filas.
- [ ] Integrar retenção, contabilização e liberação.
- [ ] Não manipular banco ou spool interno diretamente.

**Critério de conclusão:** HECATE controla política e autorização sem acoplamento não suportado ao SavaPage.

### 3.1.10. CUPS

- [ ] Configurar filas físicas no servidor Linux.
- [ ] Restringir exposição direta aos clientes.
- [ ] Definir drivers/IPP Everywhere quando aplicável.
- [ ] Integrar fluxo SavaPage -> CUPS -> impressora.

**Critério de conclusão:** transporte de impressão centralizado e controlado.

### 3.1.11. HECATE Agent

- [ ] Implementar serviço nativo `hecate-agent` via systemd.
- [ ] Definir API local de operações fechadas.
- [ ] Proibir shell arbitrário e `sudo` genérico pelo PHP.
- [ ] Implementar autenticação, autorização e auditoria entre Web e Agent.

**Critério de conclusão:** operações privilegiadas isoladas da aplicação web.

### 3.1.12. Cadastro, descoberta e telemetria de impressoras

- [x] Implementar cadastro mínimo de impressoras no MVP Yii3.
- [x] Proteger cadastro e detecção com CSRF no fluxo web.
- [ ] Implementar descoberta via Agent.
- [ ] Priorizar IPP/IPPS e SNMPv3.
- [ ] Permitir SNMPv2c read-only como fallback controlado.
- [ ] Detectar fabricante, modelo, serial, recursos e suprimentos quando disponíveis.
- [ ] Garantir que falha de telemetria não bloqueie impressão.

**Critério de conclusão:** inventário consistente e descoberta replicável.

### 3.1.13. Organização e usuários

- [ ] Modelar OM, divisões, usuários e vínculos.
- [ ] Integrar AD e Catálogo MB sem duplicar suas responsabilidades.
- [ ] Implementar tratamento para dados ausentes ou desatualizados.

**Critério de conclusão:** contexto organizacional disponível para políticas e auditoria.

### 3.1.14. Políticas de acesso a impressoras

- [ ] Definir acesso por usuário, grupo, setor, andar ou OM.
- [ ] Validar autorização no servidor.
- [ ] Restringir impressão direta quando tecnicamente possível.

**Critério de conclusão:** apenas usuários autorizados acessam cada recurso de impressão.

### 3.1.15. Cotas P&B e colorida

- [ ] Validar Ledger transacional, lançamentos compensatórios e reconciliação de saldos com testes de concorrência.

- [ ] Implementar saldos separados P&B/colorido.
- [ ] Implementar `disponível = alocado - consumido - reservado`.
- [ ] Reservar antes da liberação.
- [ ] Converter reserva em consumo conforme accounting confirmado, inclusive consumo parcial.
- [ ] Liberar reserva em falha, cancelamento ou expiração confirmados sem consumo; preservar saldo reservado em resultado incerto até reconciliação.
- [ ] Implementar comportamentos BLOQUEAR, AVISAR_E_PERMITIR e EXIGIR_APROVACAO.

**Critério de conclusão:** reservas e consumo sem dupla contabilização, respeitando a política de limite. Na política BLOQUEAR, novas reservas não podem exceder o saldo disponível.

Permanece aberta a representação de excedente em AVISAR_E_PERMITIR e EXIGIR_APROVACAO, inclusive quando o consumo real superar a estimativa reservada. Accounting deve preservar o consumo real; não truncar valores para aparentar saldo não negativo. O código atual implementa somente BLOQUEAR.

### 3.1.16. Transferência de cotas

- [ ] Implementar transferência autorizada entre unidades organizacionais.
- [ ] Validar saldo e concorrência.
- [ ] Registrar origem, destino, quantidade, responsável, motivo e timestamp.

**Critério de conclusão:** transferências rastreáveis e transacionais.

### 3.1.17. Contratos

- [ ] Implementar contrato por consumo.
- [ ] Implementar contrato por franquia mensal.
- [ ] Manter valores P&B e colorido separados.
- [ ] Separar franquia contratual da distribuição interna de cotas.

**Critério de conclusão:** consumo contratual apurável e auditável.

### 3.1.18. Jobs e liberação segura

- [ ] Validar transições de estado, idempotência e recuperação de resultados externos incertos sem duplicar impressão.

- [ ] Sincronizar jobs retidos no SavaPage.
- [ ] Validar ownership, política, impressora e cota antes da liberação.
- [ ] Implementar PIN HECATE com hash forte, expiração e rate limit.
- [ ] Liberar por interface suportada pelo SavaPage.
- [ ] Auditar sucesso, falha e cancelamento.

**Critério de conclusão:** nenhum job é liberado sem autorização e rastreabilidade.

### 3.1.19. Monitoramento, diagnóstico e suprimentos

- [ ] Monitorar HECATE, PostgreSQL, SavaPage, CUPS e Agent.
- [ ] Coletar telemetria de impressoras sem bloquear o fluxo principal.
- [ ] Exibir status operacional e suprimentos.
- [ ] Implementar diagnóstico acionável para suporte local.

**Critério de conclusão:** equipe local consegue identificar indisponibilidades e causas prováveis.

### 3.1.20. Segurança e auditoria

- [ ] Implementar autenticação e autorização de menor privilégio.
- [x] Manter CSRF em operações web mutáveis do MVP atual.
- [ ] Implementar headers de segurança.
- [ ] Evitar XSS, SQL injection, SSRF, command injection e traversal.
- [ ] Não registrar secrets, PIN ou conteúdo documental.
- [ ] Preservar trilha de auditoria administrativa.

**Critério de conclusão:** controles de `docs/SEGURANCA.md` implementados e testados.

### 3.1.21. Testes e homologação técnica

- [x] Manter smoke test coerente com o autoload Yii3.
- [x] Configurar execução de QA integral no CI; não comprova pipeline aprovado após a migração do baseline (ver 3.1.4 e 4.1).
- [ ] Expandir testes unitários além do smoke test.
- [ ] Criar testes de integração de banco e serviços críticos.
- [ ] Testar autorização, cotas, concorrência e release.
- [ ] Testar falhas de LDAP, Catálogo, SavaPage, CUPS e Agent.
- [ ] Validar regressão visual/funcional Playwright, WCAG 2.2 AA com revisão manual complementar (teclado, foco, zoom/reflow, contraste, mensagens e alternativa dos gráficos), responsividade, estados vazio/erro/loading, navegação RBAC e ausência de dependência central em runtime; registrar capturas, resultados e limitações.

**Critério de conclusão:** cenários críticos de autorização, impressão, falhas e concorrência aprovados; QA e regressão UI registrados com commit, resultados e revisão manual de acessibilidade, sem confundir testes técnicos com homologação institucional.

### 3.1.22. Empacotamento e distribuição

- [ ] Definir artefatos RPM/OCI.
- [ ] Publicar artefatos homologados no Nexus institucional.
- [ ] Validar o item de distribuição UI: receber artefato @olimpo/ui-vue versionado e independente de registry, verificar origem/commit, SemVer e hash, importar no Nexus autorizado sob responsabilidade HECATE e comprovar instalação por versão exata/lockfile. Não pressupor registry configurado. Este item, não o pacote integral 3.1.22, é pré-requisito do consumo UI.
- [ ] Definir versão, assinatura e rollback.
- [ ] Manter Nexus fora do caminho crítico de execução do serviço.

**Critério de conclusão:** origem, integridade, versões, lockfiles, build, artefatos RPM/OCI aplicáveis, instalação e rollback comprovados, assets locais e operação sem consulta ao OLIMPO/Nexus em runtime, sem download arbitrário da Internet.

### 3.1.23. Implantação piloto

- [ ] Selecionar OM piloto.
- [ ] Implantar VM dedicada.
- [ ] Validar integrações e fluxo completo.
- [ ] Medir incidentes, consumo e experiência operacional.
- [ ] Registrar correções antes da replicação.

**Critério de conclusão:** piloto executado e aprovado tecnicamente.

### 3.1.24. Documentação operacional

- [ ] Manual de implantação.
- [ ] Manual de operação.
- [ ] Checklist de instalação.
- [ ] Checklist de validação.
- [ ] Guia de filas e bloqueio de impressão direta.
- [ ] Guia de backup, restore e troubleshooting.

**Critério de conclusão:** equipe local consegue instalar, operar e diagnosticar a solução.

### 3.1.25. Replicação institucional

- [ ] Parametrizar diferenças por OM.
- [ ] Evitar forks locais da aplicação.
- [ ] Definir processo de atualização e rollback.
- [ ] Validar replicação em OM com porte diferente do piloto.

**Critério de conclusão:** implantação repetível sem customização estrutural por OM.

### 3.1.26. Release 1.0

- [ ] Todos os pacotes críticos concluídos.
- [ ] QA e testes aprovados.
- [ ] Documentação operacional publicada.
- [ ] Artefatos versionados e distribuíveis.
- [ ] Segurança e backup validados.
- [ ] Piloto aprovado.

**Critério de conclusão:** HECATE 1.0 apto para implantação institucional controlada.

# 4. MVP — recorte de validação

O MVP não é mantido em documento separado. Este recorte define o mínimo necessário para validar a arquitetura antes da implantação completa.

## 4.1. Escopo do MVP

- [x] Base web Yii3 estruturada a partir do `yiisoft/app`.
- [x] HTTP PSR-7/PSR-17, middleware PSR-15 e container DI/PSR-11.
- [x] PostgreSQL configurado e migration inicial criada.
- [x] Dashboard inicial.
- [x] Cadastro e listagem de impressoras.
- [x] CSRF nas operações mutáveis já implementadas.
- [x] `composer.lock` versionado.
- [ ] ECS, Rector, PHPStan, Psalm e PHPUnit integrados ao `composer qa`, com Lefthook homologado localmente.
- [x] GitHub Actions executando QA integral antes da migração do baseline.
- [ ] Migration inicial executada e validada em PostgreSQL local.
- [ ] Aplicação iniciada localmente e fluxos web básicos validados.
- [ ] Integração mínima com identidade, SavaPage e CUPS demonstrada.
- [ ] Primeira descoberta de impressora pelo `hecate-agent` demonstrada.

### 4.1.1. Estado da evolução arquitetural

O código contém componentes por módulo para Printing, Quota, IdentityAccess, Audit e Monitoring, com consultas SQL, DTOs e um esqueleto de reserva/solicitação de release. A migration `M260911210000ReleaseArchitectureSlice` está presente, além da migration inicial. Isso registra implementação parcial, não homologação.

O login ainda é demonstrativo; o gateway configurado é `UnavailableHeldJobGateway`. Os testes atuais não demonstram o fluxo novo. A consolidação documental e arquitetural não altera por si só o estado dos critérios de aceite.

Pendências de validação da fatia arquitetural, associadas às POCs 1, 3, 4 e 6:

- [ ] Validar ambas as migrations em PostgreSQL isolado e registrar versão, comando e resultado.
- [ ] Testar cadastro/listagem e indicadores SQL, defaults, mapeamento de tipos e erros esperados.
- [ ] Demonstrar identidade confiável, permissão e escopo divisão/impressora no fluxo integrado.
- [ ] Testar reserva e auditoria atômicas, rollback, idempotência e concorrência com conexões independentes.
- [ ] Integrar PIN e homologar release de job já retido no SavaPage.
- [ ] Demonstrar accounting e reconciliação de solicitações aceitas, pendentes ou de resultado desconhecido.

## 4.2. POCs críticas

- [ ] **POC 1 — Base Yii3:** bootstrap HTTP, DI, middleware, CSRF, PostgreSQL, migration, dashboard, cadastro/listagem e QA.
- [ ] **POC 2 — Clientes Windows e Ubuntu:** validar username, documento, origem, páginas, P&B/colorida e envio ao SavaPage sem prompts redundantes.
- [ ] **POC 3 — Hold/release SavaPage:** liberar job já retido exclusivamente por interface suportada, sem acesso direto a banco/spool e sem automação de UI.
- [ ] **POC 4 — ACL por divisão:** materializar no SavaPage as impressoras permitidas por divisão.
- [ ] **POC 5 — Exceção temporária:** permitir acesso excepcional auditado sem alterar grupos do AD.
- [ ] **POC 6 — Accounting e cota:** validar contagem P&B/colorida e reserva transacional antes do release.
- [ ] **POC 7 — Descoberta multi-vendor:** validar IPP/IPPS, SNMPv3, SNMPv2c read-only e EWS/API conforme disponibilidade.
- [ ] **POC 8 — Catálogo MB:** validar lookup, lotação/divisão, cache, indisponibilidade, divergência e override auditado.

## 4.3. Fluxos mínimos a demonstrar

```text
usuário Samba AD
  -> Catálogo MB informa divisão
  -> HECATE aplica política
  -> usuário visualiza apenas impressoras autorizadas
```

```text
job -> SavaPage retém
    -> HECATE valida identidade/política/cota/impressora
    -> reserva cota
    -> usuário confirma com PIN
    -> SavaPage libera
    -> CUPS entrega
    -> accounting confirma consumo
```

Em falha, cancelamento ou expiração confirmados sem consumo, a reserva deve ser devolvida sem incrementar consumo. Timeout ou interrupção após envio não comprova falha: preservar a reserva e reconciliar o resultado antes de devolver saldo ou reenviar. Accounting deve tratar consumo efetivo, inclusive parcial, sem duplicação.

## 4.4. Critérios de aceite do MVP

- [ ] Validar LDAPS, sincronização cron, revogação, escopo, sessões PHP, MFA opcional e identidade do proprietário do job.

- [ ] Base Yii3 executável e reproduzível.
- [ ] Migration PostgreSQL validada.
- [ ] Identidade institucional consumida sem escrita no AD.
- [ ] Associação usuário -> divisão demonstrada.
- [ ] Política divisão -> impressora demonstrada.
- [ ] Job retido e liberado pelo HECATE via integração suportada.
- [ ] Accounting P&B/colorida confiável.
- [ ] Reserva de cota transacional demonstrada.
- [ ] Auditoria básica disponível.
- [ ] Cadastro e descoberta de impressora demonstrados.
- [ ] Monitoramento mínimo da stack disponível.
- [x] Pipeline de QA aprovado no recorte do commit registrado em 3.1.4; não encerra os demais critérios do MVP.

## 4.5. Fora do MVP

- alta disponibilidade;
- cluster PostgreSQL;
- substituição integral do parque de impressoras;
- OCR de páginas EWS;
- browser headless para telemetria;
- aplicativo móvel nativo;
- MFA obrigatório;
- automação de alterações no Samba AD.

# 5. Incremento de leitura e integrações institucionais

As decisões das seções 20–22 de [DECISOES.md](DECISOES.md) estão aceitas arquiteturalmente. Não comprovam implementação ou homologação. Este incremento não altera silenciosamente o recorte do MVP da seção 4.

## 5.1. Leitura e escrita

- [ ] Integrar identidade confiável, RBAC e resolução obrigatória de escopo nas leituras de inventário e indicadores.
- [ ] Distinguir administrador geral da OM e gestor com contratos autorizados, preservando segregação funcional.
- [ ] Testar acesso negado, escopo vazio, troca indevida de contrato/divisão e ausência de vazamento em totais, filtros, paginação e exportações.
- [ ] Integrar autorização e auditoria no cadastro de impressoras.

Na revisão documental, `src/Web/Printer/Index/Action.php` chama `PrinterListQuery::all()` sem autorização/escopo; `src/Web/HomePage/Action.php` usa `InventoryMetricsQuery::get()` com totais globais. A consulta `availableTo()` limita por divisão, mas está ligada a `print.release`; não representa a permissão de acompanhamento contratual. Correção mínima: resolver identidade/permissão/escopo no servidor e exigir esse escopo nas consultas, concedendo visão global apenas explicitamente.

`src/Printing/Application/RegisterPrinter.php` grava sem ator, política ou auditoria. Correção mínima: incorporar autorização do cadastro e registro auditável junto à persistência. O middleware atual em `config/web/di/application.php` oferece sessão e CSRF, mas não autenticação institucional/RBAC. CSRF não substitui esses controles. A implementação desses ajustes exige testes e permanece pendente; esta revisão não refatora o código.

A ação `src/Web/Printer/Detect/Action.php` apenas verifica existência e redireciona; não chama o agente nem coleta telemetria. Ao implementar a integração, autorizar a operação e o alvo antes da chamada e auditar seu resultado. A presença do botão e do CSRF não comprova descoberta funcional.

## 5.2. Catálogo MB e Samba AD

Não há integração funcional com o Catálogo MB nem sincronização institucional implementada em `src/` e `config/` na revisão deste incremento.

- [ ] Homologar endpoint, autenticação, TLS e credencial própria da OM para consulta ao Catálogo MB.
- [ ] Confirmar identificação da OM com o operador e tratar divergências com o domínio AD.
- [ ] Implementar cache local somente leitura, atualização diária e ação **Sincronizar agora**.
- [ ] Preservar último snapshot válido e mostrar `last_success_at`, versão/hash e falha de refresh.
- [ ] Correlacionar estrutura institucional com usuários e grupos consultados em leitura no Samba AD, sem alterar o domínio.
- [ ] Testar indisponibilidade, credencial revogada, dados divergentes, atualização e restore.

**Critério de conclusão:** identidade e estrutura institucional da OM são obtidas da fonte oficial, correlacionadas com o AD e atualizadas de forma rastreável, sem bloquear a impressão durante falha temporária da integração.
