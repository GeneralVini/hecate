# Identidade Visual HECATE

## 1. Nome e posicionamento

Nome do produto: **HECATE**.

Descrição institucional:

> **Plataforma Institucional de Governança e Controle de Impressão**

O HECATE não deve ser apresentado como simples agregador de ferramentas. Sua identidade precisa comunicar que existe uma camada de governança acima dos componentes técnicos.

## 2. Conceito visual

A identidade combina referência mitológica a Hécate com governança, controle, acesso, impressão e rastreabilidade.

A leitura visual deve seguir esta hierarquia:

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

Os três portais continuam como elemento central da linguagem visual:

- **Identidade** — autenticação, origem do usuário e vínculo institucional;
- **Controle** — aplicação das regras de impressão, retenção, contabilização e liberação;
- **Dados** — persistência, auditoria e serviços da aplicação.

Os portais representam uma passagem controlada: o usuário não alcança diretamente o recurso final; ele atravessa identidade, regras e controles definidos pela governança.

## 3. Elementos visuais

Elementos permitidos:

- Hécate em composições institucionais e hero;
- chave;
- tocha;
- lua tríplice;
- caminhos, portais e limiares;
- Rio de Janeiro, incluindo Cristo Redentor e Pão de Açúcar, como cenário institucional;
- documentos e fluxo de impressão;
- controle de acesso;
- monitoramento e telemetria;
- estrela dourada como elemento de assinatura institucional.

A personagem adotada em `avatar.png` é a referência canônica para novas composições: rosto, cabelo, linguagem do traje azul-marinho/preto com dourado, tocha, chaves e presença dos dois lobos negros devem manter continuidade visual. Os lobos atuam como guardiões, em posição de alerta e voltados ao observador, mas permanecem subordinados visualmente à personagem e aos portais.

A lua deve aparecer somente como **lua tríplice associada à Hécate**. Evitar uma segunda lua física no céu, pois ela cria redundância visual e divide a hierarquia da composição.

Na direção visual alvo, não inserir logos de componentes técnicos nas artes institucionais (hero, login e dashboard). Identidade, Controle e Dados são metáforas; diagramas técnicos separados podem usar marcas oficiais quando apropriado. Os assets atuais permanecem até aceite visual e autorização.

Evitar:

- excesso de fantasia sem relação com o produto;
- tratar ferramentas como se fossem a própria governança;
- navios como elemento principal da marca;
- cães/lobos como elemento central da identidade;
- símbolos que remetam a Atena, como lança/escudo;
- textos técnicos excessivos dentro das artes operacionais;
- glow intenso em áreas destinadas a controles da interface;
- segunda lua no céu quando a lua tríplice de Hécate já estiver presente;
- `APP-PRINT`.

## 4. Paleta

**Planejamento de 28/11/2026:** implementação e homologação pendentes; observar [estado vigente e autorização](../README.md).

A paleta alvo preserva a identidade azul-marinho/dourado com fundo neutro para uso prolongado. ÉGIDE é referência cromática, não dependência tecnológica. O dourado de seção é o efetivo `--egide-theme-section-heading` escuro ([paleta ÉGIDE](https://github.com/GeneralVini/egide/blob/main/resources/palettes/egide.scss)); não usar #D9AE5D como referência dos headers.

| Papel | Cor alvo |
| --- | --- |
| Fundo principal | `#0D131C` |
| Cards e painéis | `#14283D` |
| Topbar, menubar e footbar | `#0B2F57` |
| Campos e superfícies secundárias | `#193652` |
| Seleção ativa | `#164A7B` |
| Headers e títulos de seção | `#E8D28D` |
| Destaques institucionais e foco | `#C9A64B` |
| Labels | `#FFFFFF`, peso 700 |
| Valores e texto operacional | `#FFFFFF`, peso normal |
| Textos auxiliares/placeholders | `#B7C9D8` |
| Divisórias decorativas | `#465D74` |
| Bordas funcionais de campos | `#7893AC` |

Estados independentes da marca: sucesso #54D195, alerta #F0C96A, erro #FF8B98, informação/links #81CFFF. Cor acompanhada de texto/ícone; contraste WCAG 2.2 AA a validar nos estados reais aplicáveis, inclusive foco, hover, portais e fundos com arte; estados desabilitados devem continuar distinguíveis. Combinar automação e revisão manual de teclado, foco, zoom/reflow, legibilidade, mensagens e interpretação dos gráficos. Botão primário candidato em ouro institucional com texto escuro, sujeito a teste. O pacote OLIMPO fornece contratos semânticos --ol-*; a paleta fica exclusivamente no tema HECATE, incluindo Reka Portals.

## 5. Assets oficiais

Os assets são separados entre **masters editoriais** e **derivados de produção**.

```text
resources/branding/originals/  -> fontes preservadas, fora da árvore pública
public/branding/               -> arquivos otimizados servidos pelo navegador
```

Assets publicados (inventário atual; nenhuma substituição nesta revisão):

Referência canônica do símbolo: [OLIMPO — public/images/projects/hecate.png](https://github.com/GeneralVini/olimpo/blob/8f8198b0a4ef6b0c82d6facd6d9de8b9910df24b/public/images/projects/hecate.png), verificado em leitura em 28/11/2026 no commit `8f8198b0a4ef6b0c82d6facd6d9de8b9910df24b` (branch feature/olimpo-territorial), blob Git SHA `9e7d8513c08f267606fda1f924f5c2d679d3f3d4`. Esta é a proveniência do PNG de referência, não prova equivalência de masters/derivados nem autorização de substituição. Comparar com o master HECATE antes de gerar logos/favicons; preservar imagem original, sem redesenho ou ampliação artificial. Preservar avatar até revisão específica.

- `logo-horizontal.png`
- `logo-vertical.png`
- `symbol.png`
- `avatar.png`
- `favicon-16x16.png`
- `favicon-32x32.png`
- `favicon-48x48.png`
- `favicon-180x180.png`
- `favicon-192x192.png`
- `favicon-512x512.png`
- `login-background.jpg`
- `dashboard-background.jpg`
- `hecate-hero.jpg`

Os masters não devem ser referenciados pela aplicação e não devem sofrer compressão destrutiva. Para uma nova arte, substituir o master correspondente em `resources/branding/originals/` e gerar novamente o derivado de produção.

### 5.1. Otimização para produção

A otimização é explícita e não integra `composer install`, `composer fix` ou o pipeline normal de QA.

Inicialização dos masters a partir dos arquivos atualmente publicados, sem sobrescrever um master existente:

```bash
make branding-bootstrap
```

Geração dos derivados:

```bash
make branding-optimize
```

O script `scripts/optimize-branding.sh` adota:

- ImageMagick para resize, remoção de metadados e compressão JPEG;
- `pngquant` para PNG quando disponível;
- JPEG qualidade 82 por padrão para `hecate-hero.jpg`, `login-background.jpg` e `dashboard-background.jpg`;
- limite máximo de 1920x1080 para as artes horizontais, sem ampliar imagens menores;
- faixa de qualidade 80–95 por padrão para PNGs;
- resize nominal dos favicons para o tamanho indicado no próprio nome.

Parâmetros podem ser alterados na execução:

```bash
HECATE_BRANDING_JPEG_QUALITY=84 \
HECATE_BRANDING_PNG_MIN_QUALITY=82 \
HECATE_BRANDING_PNG_MAX_QUALITY=96 \
make branding-optimize
```

A finalidade é impedir que masters de 2–4 MB sejam servidos diretamente ao navegador. A validação final continua visual: rosto e cabelo da personagem, céu e degradês, fogo/dourado e legibilidade dos elementos dos portais devem ser conferidos após cada geração.

### 5.2. Resolução de URLs de branding

A localização física em `public/branding/` não autoriza o uso de URLs absolutas como `/branding/...` no código da aplicação.

A resolução em runtime é centralizada em `BrandingAsset`, usando o `AssetManager` do Yii. O bundle usa `@public/branding` como `basePath` e `@baseUrl/branding` como `baseUrl`, permitindo implantação na raiz do host, em subdiretório, em multisite, atrás de reverse proxy ou em outro sistema operacional sem alterar PHP, CSS ou JavaScript.

Regras:

- PHP obtém assets por `AssetManager::getUrl(BrandingAsset::class, $arquivo)`;
- `MainAsset` declara dependência de `BrandingAsset`;
- CSS não contém URL física de branding: backgrounds são fornecidos pela view/layout por custom properties após resolução pelo Yii;
- JavaScript não concatena `/branding`, host, porta ou `baseUrl`;
- não criar helper paralelo nem variável PHP específica para cada asset quando o `AssetManager` já resolve a URL;
- qualquer novo asset institucional deve ser incorporado ao mesmo contrato.

## 6. Uso dos assets

### Logo horizontal

Uso preferencial em topbar, tela de login, README, apresentações e documentação.

### Logo vertical

Uso preferencial em capas, splash institucional, páginas de apresentação e materiais verticais.

### Símbolo isolado

Uso preferencial em sidebar recolhida, avatar do produto, loader, cards institucionais e favicons derivados.

### Avatar HECATE

`avatar.png` é o retrato institucional da personagem e a referência visual canônica para novas artes. Uso principal no slide 2 do manual (`Quem é HECATE?`) e em materiais que precisem apresentar a personagem sem a narrativa completa dos portais.

### Favicons

Usar os tamanhos apropriados no `<head>` e em futuro manifest/PWA quando aplicável. As URLs também devem ser obtidas por `BrandingAsset`.

### Background de login

A imagem é o cenário visual; o formulário continua sendo renderizado pela aplicação Yii3.

Requisitos:

- preservar área de escape para usuário, senha e ação de entrada;
- manter Hécate e os lobos à esquerda e os portais no eixo direito quando a composição for completa;
- manter a área inferior sob os portais deliberadamente escura, estável e com baixo ruído visual;
- evitar glow intenso azul, dourado ou violeta na área do formulário;
- não desenhar campos ou botão na própria imagem;
- manter leitura limpa em resoluções diferentes;
- usar overlay apenas quando necessário para casar arte e formulário;
- manter o rodapé institucional em HTML/CSS;
- fornecer o background ao CSS por custom property com URL resolvida pelo Yii.

Rodapé aprovado:

```text
                         ✦
PLATAFORMA INSTITUCIONAL DE GOVERNANÇA E CONTROLE DE IMPRESSÃO
CTIM - YYYY                                      CC(EN) HONORATO
```

### Background do dashboard

Fundo sólido #0D131C prioritário para trabalho operacional prolongado; background pictórico opcional, discreto e de baixo contraste, sem interferir em dados. Resolver URL via BrandingAsset, não incorporar texto funcional. 

### Hero HECATE

Arte institucional 16:9 para README, apresentações e onboarding; Hécate, portais e guardiões subordinados, lua tríplice única, cenário institucional e área segura de composição. Sem logos técnicos, excesso de textos rasterizados ou referência intencional a pessoa real. Não usar como fundo permanente de tabelas. Novas artes e derivados somente após aprovação visual; masters e pipeline preservados.

## 7. Layout da aplicação

O HECATE propõe o **AdminShell compartilhado do OLIMPO** (DEC-051/053/064), com topbar, menubar, main e footbar; identidade própria e autorização no backend. O pacote @olimpo/ui-vue permanece candidato; sua integração e distribuição no escopo HECATE estão pendentes (ver IMPLANTACAO.md). A sidebar recolhível mantém símbolo e navegação agrupada por domínio, com estado selecionado, teclado e aria-current.

Estrutura de referência:

```text
+-------------------------------------------------------------+
| Topbar: HECATE | OM ativa | jobs | governança | usuário   |
+---------------+---------------------------------------------+
| Sidebar       | Breadcrumb / contexto                     |
| retrátil      +---------------------------------------------+
|               | Governança: políticas, papéis, cotas...   |
|               |                                             |
|               | Conteúdo operacional                       |
|               |                                             |
+---------------+---------------------------------------------+
|          Footbar DEC-053 — três linhas centrais            |
+-------------------------------------------------------------+
```

### Sidebar

Agrupamentos de referência:

```text
Dashboard

Impressão
  Impressoras
  Filas
  Jobs pendentes
  Liberação

Organização
  Divisões
  Usuários

Governança
  Políticas
  Papéis e aprovações
  Cotas
  Contratos
  Indicadores

Operação
  Monitoramento
  Auditoria

Sistema
  Integrações
  Configurações
```

A sidebar deve ser recolhível e manter o símbolo HECATE quando compactada.

### Topbar

Deve priorizar contexto operacional e institucional:

- marca HECATE;
- OM ativa;
- jobs pendentes;
- estado resumido da governança/stack;
- usuário autenticado.

### Footerbar

Estrutura compartilhada do OLIMPO, DEC-053: três linhas centralizadas na largura total abaixo de menu e conteúdo, também no login:

```text
GOVERNANÇA, CONTROLE E RASTREABILIDADE
CTIM - [ANO]
HECATE — Governança e Controle de Impressão
```

Ano corrente na renderização, nunca fixo. HTML acessível e responsivo; primeira e terceira linhas douradas, segunda branca. Sem assinatura lateral de autoria, estrela obrigatória, slogan repetido na topbar ou texto incorporado a imagem. CTIM identifica o proponente/piloto, não homologação. Implementação do componente compartilhado pendente.

## 8. Dashboard

O dashboard deve ser operacional, não decorativo.

A camada de governança deve aparecer antes dos indicadores técnicos, explicitando:

- políticas;
- papéis;
- cotas;
- aprovações;
- auditoria;
- indicadores.

Blocos operacionais desejados:

- fila de impressão;
- jobs pendentes/liberação;
- consumo P&B/colorido;
- consumíveis/suprimentos;
- atividade recente;
- estado do stack;
- impressoras online/offline;
- fluxo de autorização;
- impressão por divisão;
- consumo contratual;
- alertas.

A hierarquia visual deve deixar evidente primeiro o que exige decisão ou ação do operador. Indicadores acionáveis levam à listagem autorizada com filtros aplicados: impressoras indisponíveis, jobs pendentes, cotas próximas do limite, alertas e diagnóstico. Exibir período, unidade, última atualização e estados vazio/erro/carregamento; ECharts local, legenda e alternativa textual/tabela, sem depender só de cor. Não inventar dados em falha de integração.

## 9. Tela de login

A tela de login usa `login-background.jpg` como cenário e `logo-horizontal.png` no painel de autenticação. Ambos são resolvidos em runtime por `BrandingAsset`.

O formulário utiliza Yii3 e autenticação direta LDAPS; o HECATE não armazena senhas institucionais. Vue 3 e Reka UI orientam componentes reutilizáveis; Apache ECharts orienta dashboards. Preservar a identidade visual e assets oficiais.

## 10. Tipografia e componentes

- fontes de sistema legíveis para interface;
- serifada apenas em títulos institucionais quando adequada;
- headings fortes sem excesso de caixa alta;
- cards sólidos #14283D, compactos; headers dourados #E8D28D (páginas 24–28 px, seções 18–20 px), labels brancos peso 700 (14 px), valores regulares; controles em torno de 40 px; bordas moderadas e foco visível;
- tabelas para dados densos;
- badges para status;
- bordas e realces dourados discretos;
- animações somente quando ajudarem a indicar estado.

Navegação por domínio, breadcrumb em páginas internas, filtros persistidos ao voltar à listagem, paginação e ordenação no servidor, validação junto ao campo, feedback de estado e confirmações Reka UI. Priorizar desktop e adaptar a tablet/celular; WCAG 2.2 AA, zoom, teclado, foco e responsividade a validar por Playwright e revisão manual conforme DESENVOLVIMENTO.md. Catálogo /preview/ui apenas desenvolvimento, dados sintéticos. Componentes compartilhados evoluem sob demanda; Figma e Storybook fora do fluxo obrigatório.

## 11. Status e semântica visual

Estados operacionais devem ser inequívocos:

- OK / online;
- atenção;
- crítico;
- indisponível;
- pendente;
- bloqueado;
- expirado.

Cor nunca deve ser o único meio de comunicar estado: combinar cor, texto e ícone.

## 12. Princípio de design

O visual do HECATE deve transmitir:

**governança, controle, rastreabilidade, segurança e operação institucional**.

A mitologia e o cenário sustentam a identidade visual. As ferramentas demonstram a implementação. A governança, porém, precisa permanecer como a mensagem principal da solução.
