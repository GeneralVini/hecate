# HECATE

> **Estado vigente — 14/11/2026: HÉCATE e TÊMIS em standby, por orientação expressa do responsável.** A revisão arquitetural e documental de 28/11/2026 foi autorizada, sem retomada geral dos planos locais. Permanece o reconhecimento documental de [PEBA](https://github.com/GeneralVini/peba) e [OLIMPO](https://github.com/GeneralVini/olimpo). Os planos locais ficam suspensos; retomada exige orientação expressa. O vínculo não comprova integração implementada ou homologada.

Plataforma Institucional de Governança e Controle de Impressão

![HECATE — Governança e Controle de Impressão](public/branding/hecate-hero.jpg)

HECATE é a plataforma institucional destinada a padronizar, governar, controlar e auditar o serviço de impressão nas OM. O produto organiza políticas, papéis, cotas, contratos, aprovações, liberação, auditoria, indicadores e operação do serviço.

```text
HECATE
Governança e Controle de Impressão
        ↓
Políticas · Papéis · Cotas · Aprovações · Auditoria · Indicadores
        ↓
Identidade | Controle | Dados
        ↓
Samba AD/LDAPS | SavaPage/CUPS | PostgreSQL/Podman
```

## Estado atual

A `main` está em estágio de **POC**. Há base HTTP/DI, persistência PostgreSQL, cadastro e consultas iniciais de inventário, além de componentes preliminares para reserva e liberação.

Ainda precisam ser demonstrados de ponta a ponta os fluxos de autenticação institucional, autorização, integração SavaPage, contabilização, concorrência e recuperação de falhas.

A [EAP](docs/EAP.md) é a fonte única de acompanhamento da entrega, incluindo escopo, POCs, critérios de aceite e pendências do MVP.

## Direção arquitetural

A direção adotada é **Yii3 + PostgreSQL + monólito modular + KISS + arquitetura evolutiva**.

> **A complexidade deve ser justificada pelo problema real.**

Adotar YAGNI e evolução incremental, considerando a manutenção por um único desenvolvedor assistido por IA. Organizar por responsabilidade, preferir SQL explícito e parametrizado via Yii DB quando apropriado e usar DTOs/read models específicos nas fronteiras que os justifiquem. ActiveRecord não deve funcionar como modelo compartilhado da aplicação.

A direção API-first preserva as views atuais. Leitura com escopo autorizado e escrita protegida estão detalhadas na arquitetura; seu acompanhamento está na [EAP](docs/EAP.md#5-incremento-de-leitura-e-integrações-institucionais). Cada OM opera sua própria instalação HECATE.

As decisões e seus motivos estão em [DECISOES.md](docs/DECISOES.md). A arquitetura e as integrações estão em [ARQUITETURA.md](docs/ARQUITETURA.md).

## Arquitetura de referência

```text
Samba AD da OM ----LDAPS----> HECATE <------ Catálogo MB
                                 |
                                 v
Cliente ---------------------> SavaPage
                                 |
                                 v
                               CUPS
                                 |
                                 v
                             Impressora
```

Responsabilidades principais:

- **Samba AD:** identidade institucional;
- **Catálogo MB:** atributos funcionais e organizacionais;
- **HECATE:** governança, políticas, cotas, contratos, aprovações e auditoria;
- **SavaPage:** retenção, contabilização e controle do fluxo de impressão;
- **CUPS:** filas físicas e transporte ao equipamento;
- **PostgreSQL:** persistência;
- **hecate-agent:** operações locais, descoberta e diagnóstico;
- **Nexus:** distribuição institucional de artefatos homologados.

## Plataforma web

A `main` utiliza o template oficial **Yii3 Web Application** (`yiisoft/app`) como referência estrutural do backend, com HTTP PSR-7/PSR-17, middleware PSR-15, DI e roteamento explícito.

Frontend selecionado: Vue 3, Reka UI e Apache ECharts. Views Yii3 podem coexistir, sem impor SPA. Autenticação direta LDAPS, sincronização por cron/Yii3 Console, Yii3 RBAC contextual, sessões em arquivos PHP e MFA opcional. Keycloak fora da arquitetura alvo, retirada definitiva após homologação. GLPI, MariaDB e Redis não integram a solução; ÉGIDE e OLIMPO são referências sem dependência de execução.

Estrutura principal atual:

```text
assets/
config/
public/
src/
tests/
runtime/
yii
```

A organização modular está em evolução e deve acompanhar o domínio real, sem criação antecipada de camadas vazias.

## Primeira execução

Prepare PHP, Composer, PostgreSQL e Lefthook conforme [DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md#2-ambiente-local). O baseline de segurança local também requer Python 3.10+ com `venv`, Java 17+, `curl` e `sha256sum`. Depois:

```bash
git clone https://github.com/GeneralVini/hecate.git
cd hecate
git switch main
make setup
```

O bootstrap instala dependências pelo lockfile, configura hooks, prepara Semgrep CE e OWASP ZAP em `.tools/` e executa as verificações locais. Essas ferramentas são executadas nativamente; Docker não faz parte do baseline de desenvolvimento.

## Qualidade e segurança

```bash
composer qa        # qualidade: ECS, Rector, PHPStan, Psalm e PHPUnit
composer security  # Composer Audit + Psalm Taint + Semgrep CE
composer check     # QA + security
composer fix       # autocorreções determinísticas; revisar o diff
```

O baseline adotado combina PHPStan, Composer Audit, Psalm Taint Analysis, Semgrep CE e OWASP ZAP. A primeira combinação priorizada é `composer audit` + `psalm --taint-analysis`, por acrescentar análise de vulnerabilidades com pouca complexidade ao fluxo já existente. Semgrep complementa o gate estático; ZAP fica separado porque depende da aplicação em execução.

Ferramentas, hooks e manutenção de dependências têm como fontes [DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md) e [SEGURANCA.md](docs/SEGURANCA.md). O estado de validação permanece na EAP.

## Fluxo previsto de impressão

```text
Usuário envia -> SavaPage retém -> HECATE valida
-> liberação -> SavaPage -> CUPS -> impressora
-> contabilização e reconciliação
```

As cotas P&B e colorida são independentes:

```text
disponível = alocado - consumido - reservado
```

## Implantação prevista

Modelo inicial: uma VM dedicada por OM.

```text
Host nativo:
  CUPS
  SavaPage
  PostgreSQL
  hecate-agent

Podman:
  HECATE Web
```

Objetivo de instalação:

```bash
dnf install hecate
hecate-setup
```

A distribuição institucional de pacotes e imagens homologadas será feita via Nexus.

## Identidade visual

Os assets oficiais ficam em `public/branding/` e são consumidos pela aplicação por meio de `BrandingAsset`, usando o `AssetManager` do Yii para resolver URLs conforme o `baseUrl` efetivo da instalação. PHP, CSS e JavaScript não devem hardcodear `/branding/...`, domínio, subdiretório, `DocumentRoot` ou caminho dependente do SO. Backgrounds usados em CSS recebem URLs resolvidas pelo Yii por custom properties. A referência de identidade e uso está em [IDENTIDADE-VISUAL.md](docs/IDENTIDADE-VISUAL.md).

## Vínculo com o programa OLIMPO

O **HÉCATE** integra o portfólio do [OLIMPO — Programa de Transformação Digital da MB](https://github.com/GeneralVini/olimpo), que atua como **orquestrador de governança, catálogo, marcos e dependências transversais**. Este [repositório HÉCATE](https://github.com/GeneralVini/hecate) continua sendo a **fonte oficial** de código, decisões técnicas, [EAP](docs/EAP.md), requisitos, implementação, testes e releases.

O vínculo atual é **documental e de portfólio**; não cria dependência de execução, monorepo, submodule, federação ou controle pelo OLIMPO. A futura dependência de pacote visual em build é proposta aprovada para planejamento, ainda não implementada nem homologada. **Cada OM opera exclusivamente sua própria instância local do HÉCATE, sem HÉCATE Master ou hospedagem central no CTIM.** Essas premissas não são alteradas pelo vínculo.

As **DEC-050/051 do OLIMPO** adotam Yii3 para os módulos centrais e definem o repositório OLIMPO como fonte de shell, widgets e CSS/JS/assets compartilhados. **Isso não migra o HÉCATE para a aplicação central nem substitui seu BrandingAsset, logos, avatars ou backgrounds oficiais.** O HÉCATE poderá consumir algum pacote OLIMPO compatível somente após decisão e testes locais, com versão incorporada à instalação de cada OM e funcionamento sem rede central. A **DEC-052** prevê GitLab interno da MB para versões institucionais, após migração autorizada; instalações locais jamais precisam consultar GitHub/GitLab para servir assets ou imprimir. A ideia de telemetria passiva **somente de versões**, eventualmente correlacionada ao phpIPAM, continua **em avaliação externa ao HÉCATE**: nenhum coletor/cadastro central, dependência de rede para imprimir ou mecanismo de controle remoto foi aprovado no projeto. Sua adoção futura exigiria reconciliação explícita com a decisão local de não criar HÉCATE Master nem cadastro central de instâncias. A identidade visual própria em `public/branding/` e os masters em `resources/branding/originals/` permanecem preservados.

## Documentação

A documentação do projeto é deliberadamente enxuta. Não criar novo `.md` quando o conteúdo puder ser incorporado a um documento canônico existente.

- [EAP.md](docs/EAP.md) — escopo, POCs, aceite e acompanhamento;
- [ARQUITETURA.md](docs/ARQUITETURA.md) — arquitetura, boundaries, fluxos e integrações;
- [DECISOES.md](docs/DECISOES.md) — decisões técnicas e respectivos motivos;
- [DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md) — ambiente, qualidade e documentação de código;
- [SEGURANCA.md](docs/SEGURANCA.md) — controles de segurança e auditoria;
- [IMPLANTACAO.md](docs/IMPLANTACAO.md) — instalação, operação e replicação;
- [IDENTIDADE-VISUAL.md](docs/IDENTIDADE-VISUAL.md) — identidade visual e UI institucional;

O estado de implementação deve ser comprovado pela EAP e por evidências de teste; documentação arquitetural não substitui validação funcional.

## Revisão documental UI/UX — 28/11/2026

**Revisão documental de 28/11/2026:** direção aprovada para planejamento; implementação, validação técnica e homologação pendentes. Mantém-se o estado de standby no início deste README; a aprovação da baseline documental e a autorização expressa de execução são condições anteriores a código, dependências e assets. OLIMPO será fonte canônica do pacote candidato `@olimpo/ui-vue` (AdminShell, footbar DEC-053 e componentes Vue/Reka DEC-064), recebido como artefato versionado independente de registry, cuja verificação e importação no Nexus autorizado cabem ao HECATE, conforme docs/IMPLANTACAO.md, sem dependência de rede em runtime. HECATE conserva seu Yii3, PostgreSQL, LDAPS, RBAC contextual, MFA opcional, sessões PHP, BrandingAsset e instalação autônoma por OM. ÉGIDE é referência de hierarquia cromática; a paleta e as regras de interface são definidas em docs/IDENTIDADE-VISUAL.md. Dashboard acionável, sidebar recolhível, catálogo /preview/ui apenas desenvolvimento, Playwright e WCAG 2.2 AA. Figma é registro experimental; Storybook não obrigatório. Ver [identidade](docs/IDENTIDADE-VISUAL.md), [decisões](docs/DECISOES.md) e [EAP](docs/EAP.md).

## Reconhecimento documental — segurança PEBA

**Referência normativa — [PEB-RN-16](https://github.com/GeneralVini/peba/blob/main/docs/requisitos-engenharia.md#peb-rn-16--proteção-contra-manipulação-de-requisições-e-escalada-de-privilégios--04122026):** a autorização de operações e objetos protegidos deve ser verificada no backend, impedindo ampliação de privilégios por manipulação de GET, POST, JSON ou outros dados controlados pelo cliente. Quando houver integração PEBA autorizada, aplicar a segunda verificação com contexto confiável. A referência não impõe dependência de execução do PEBA. Referência para eventual retomada, respeitando as competências administrativas e a instalação local por OM, sem introduzir serviço central. O standby permanece vigente; não inicia auditoria, testes, implementação ou nova entrega.
