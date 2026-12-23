# Governança e Regras Permanentes — VETTRYX Tech

Este documento define as regras comuns da organização `vettryx`. Cada
`AGENTS.md` local deve apontar para
[a governança central](https://github.com/vettryx/.github/blob/main/AGENTS.md)
e registrar as particularidades do projeto, incluindo comandos, contratos e
estrutura. Aplique as regras técnicas aos projetos que usam os recursos
correspondentes.

---

Cada repositório declara e respeita suas próprias versões de linguagem,
framework e ferramentas nos manifestos e cabeçalhos, como `pyproject.toml`,
`Requires PHP` e `Requires at least`. Mantenha o código, o alvo do Ruff, a CI e
o deploy compatíveis com a faixa local.

## 1. Testar Antes de Produção

- Antes de cada commit, execute todas as verificações aplicáveis via ferramentas
  do projeto e exija código de saída zero. Para cada funcionalidade ou correção,
  inclua e execute testes automatizados de sucesso e falha. Não envie mudanças
  de UI, workflow, migration ou deploy para a `main`, nem publique tags ou
  versões em produção, sem validação completa.
  - **Python/Django** — Execute via Poetry `ruff check .` e a suíte completa. Em
    aplicações com `manage.py`, execute `python manage.py check`,
    `python manage.py makemigrations --check --dry-run` e
    `python manage.py test`. Em pacotes sem esse arquivo, use o comando local,
    como `python -m django test --settings=tests.settings` no UI Core.
  - **WordPress/PHP (`wp-core` e submódulos):** `php -l` em todos os arquivos
    `.php`, validação de cabeçalhos obrigatórios e inspeção do conteúdo do
    `.zip` antes de publicar.
  - **Documentação (todos):** `npx --yes markdownlint-cli2 "**/*.md"` (zero
    erros) e `git diff --check`.
  - **Scripts de deploy (Bash):** checagem de sintaxe Bash e simulação local
    antes de publicar.
  - **Interface:** checagem visual no navegador (desktop e mobile, larguras como
    320, 375, 767, 768 e 1280 px) nos temas claro e escuro, sem overflow
    horizontal e com área de toque mínima de 44 px no mobile.
- Sempre que uma ferramenta ou dependência de infraestrutura nova for adicionada
  (ex.: Gotenberg), a configuração e inicialização automática no script de
  deploy (`scripts/deploy-*.sh`) e no `docker-compose.yml` devem entrar **na
  mesma entrega**, nunca depois de erro em produção.

## 2. Git, Branches, Commits e Versionamento SemVer

- Nunca trabalhe diretamente na `main`. Use branches descritivas como
  `feat/...`, `fix/...`, `docs/...`, `refactor/...` ou `chore/...`.
- Faça commits atômicos, claros e coesos seguindo **Conventional Commits em
  português do Brasil**. Use prefixos como `feat:`, `fix:`, `docs:`,
  `refactor:`, `test:`, `chore:`, `ci:`.
- **Política SemVer:**
  - Projetos em fase de construção/refatoração ficam na série `0.x.y` até
    estabilidade validada em produção para `v1.0.0`.
  - Em produção (`1.x.y`+), toda entrega fecha com **bump de versão**
    obrigatório nos manifestos correspondentes (`pyproject.toml`, `__init__.py`
    ou `settings.py` / `VETTRYX_APP_VERSION`, cabeçalho PHP + constante de
    versão) **antes** de criar tag ou dar merge na `main`.
- Toda mudança incompatível exige uma nota de migração explícita no
  `CHANGELOG.md` com impacto e passos de adaptação. A partir de 1.0.0, aumente a
  versão major. Respeite os contratos públicos congelados, incluindo
  `API_CONTRACT.md` do UI Core durante toda a série 1.x.
- **Formatação do `CHANGELOG.md`:**
  - Siga *Keep a Changelog*. Mantenha na raiz apenas `[Unreleased]`, índice com
    links e a série major ativa. Ao encerrar uma série ou iniciar a próxima
    major, mova o histórico completo da série encerrada para
    `docs/changelogs/CHANGELOG-v<major>.md` e atualize o índice.
  - Registrar seção datada (`## [X.Y.Z] - AAAA-MM-DD`) antes do merge/tag,
    mantendo todo o histórico anterior intacto.
  - **Uma única linha por bullet**, sem hard-wrap no meio das frases (para não
    quebrar o renderizador do modal de Novidades).
  - Não duplicar cabeçalhos de seção (ex.: dois `### Corrigido` na mesma
    versão).
  - Formatar nomes de pacotes/arquivos técnicos entre crases (ex.:
    `` `vettryx-ui-core` ``) quando o parser/teste esperar
    `<code class="ui-md-code">`.
- **Milestones:** atualizar os checkboxes no `ROADMAP.md` a cada entrega
  concluída.

## 3. Tags Git, Releases e CI/CD

- Sempre rodar `git tag --sort=-v:refname` antes de sugerir ou criar a próxima
  tag.
- **Nunca forçar (`git tag -f`)** uma tag já publicada em repositório que
  dispara CI/Actions.
- Workflows consumidores (ex.: `update-ui-core.yml`) devem aceitar tanto o hash
  do objeto de tag anotada quanto o commit peeled (`refs/tags/<TAG>^{}`)
  retornado por `git ls-remote`.
- **Zero ação manual:** toda correção de pipeline, deploy, empacotamento ou
  ambiente vai no código versionado do repositório. Nunca exigir comandos
  manuais em servidor/console de cliente nem cliques manuais no GitHub Actions
  para contornar falha de workflow.
- **Deploys automatizados em diretórios dedicados do servidor:** usar
  `git fetch origin main && git reset --hard origin/main` sem `git clean -fdx`
  (preservando `.env`, `config/instance.json` e `media/`), seguido, quando
  aplicável, de instalação de dependências, `collectstatic --noinput` e
  restart/reload do serviço.
- **Builds reproduzíveis:** validar sintaxe e Markdown **depois** de atualizar
  submódulos e antes de gerar/publicar release. Não mascarar falhas reais de
  push/sync como avisos silenciosos quando isso impedir a entrega correta.
- **Empacotamento limpo (`.zip`):** sempre usar lista explícita ou exclusões
  rigorosas para nunca incluir `.git`, `.github/`, `.env`, `vendor/` legado,
  `__pycache__`, `media/`, `staticfiles/`, testes, arquivos `.md`, configs de
  lint ou código Python em pacotes WordPress.

## 4. Isolamento de UI/UX (`vettryx-ui-core`) e Zero Inline

- O **`vettryx-ui-core`** é a única fonte de design tokens (CSS Variables /
  White-Label), componentes, máscaras, modais, abas, barra fixa
  (`.vx-sticky-bar` / `.vx-summary-strip`), renderização Markdown (`.ui-md-*` /
  `vettryx_ui_core.markdown`) e visualizador/base de PDF.
- **Proibido** criar contorno visual, CSS paralelo, cores hardcoded ou
  máscara/helper duplicado na `vettryx-solutions`, `vettryx-hub` ou
  `vettryx-wp-core`.
- **Zero inline em templates HTML** — Proíba blocos `<style>`, scripts inline,
  atributos `style` e qualquer manipulador `on*`. Use apenas scripts estáticos
  versionados com `<script src="..." defer></script>`. Audite todos os templates
  automaticamente e interrompa o build em caso de violação. Use a suíte local,
  como `ThemeCSSAndTemplateAuditTests` no Solutions ou `tests/test_ui_core.py`
  no UI Core.
- Mantenha CSS e JavaScript nos arquivos estáticos indicados pelo projeto. No
  Hub e no Solutions, carregue `static/css/` e `static/js/` via
  `templates/css_includes.html` e `templates/js_includes.html`. Sirva tokens
  dinâmicos do `BrandTheme` via `/theme.css` nos projetos Django que usam o
  tema.
- **Classes semânticas padronizadas:** manter a mesma convenção em todos os
  módulos (ex.: `Editar` = `.vx-btn--primary`, `Detalhes` / `Gerar PDF` =
  `.vx-btn--secondary`, `Voltar` = `.vx-btn--ghost`, `Remover/Excluir` = perigo
  com confirmação modal declarativa).
- **Logos e White-Label:** priorizar `logo_dark` em fundos escuros (como
  sidebar) com fallback para `logo_light` e texto `brand_name` apenas sem
  imagem; `object-fit: contain`.
- **Markdown de novidades:** consumir exclusivamente os filtros
  `|render_release_notes` e `|render_release_inline` do `vettryx_ui_core`
  (bloqueando XSS e links `javascript:`).
- **Raiz limpa do `vettryx-ui-core`:** manter código exclusivamente dentro de
  `vettryx_ui_core/` (sem pastas soltas como `src/`).

## 5. Regras Específicas — Python / Django (`hub`, `solutions`, `ui-core`)

- **Gerenciador oficial:** **Poetry** (`pyproject.toml` é a fonte da verdade;
  nunca usar `pip freeze` global para gerar `requirements.txt`).
- Após cada alteração de dependências, sincronize o lock do Poetry. Nos projetos
  que distribuem `requirements.txt`, regenere o arquivo com
  `poetry export -f requirements.txt --output requirements.txt --without-hashes`
- Nunca crie `.venv/` dentro de pastas sincronizadas, como Google Drive ou
  OneDrive. Antes de criar o ambiente, execute
  `poetry config virtualenvs.in-project false --local` e confirme que o ambiente
  fica fora da pasta sincronizada.
- **Apps locais:** residem em `apps/` (adicionados ao `sys.path`, registrados e
  importados sem o prefixo `apps.`).
- **Modelos e banco de dados:**
  - Reutilizar `NoteBase` e `IdleBase` (soft delete com `idle=True`), exceto
    logs/auditoria imutáveis (como `TelemetryLog`).
  - Nunca hardcodar IDs numéricos de tabelas auxiliares no código de negócio.
  - Não alterar `Meta.db_table`, `app_name`, URLs nem slugs de módulos em
    produção sem migration planejada.
  - Usar whitelist obrigatória em `order_by` / `allowed_ordering` nas
    `CommonListView`.
  - Proteger gerações incrementais críticas (ex.: `Client.uid`) com
    `transaction.atomic` + lock.
- **Storage e Mídia:** `SFTPStorage` apenas em produção (`DEBUG=False`), usando
  storage local em desenvolvimento. Garantir que `MEDIA_URL` seja servida
  corretamente mesmo com `DEBUG=False` para logos do `BrandTheme`.
- **Contratos da Hub & Auditoria de Dependências (`sync-metadata/`):**
  - Declarar `declared_version`, `tech_stack`, `dependencies_health` e
    `depends_on` em `POST /api/v1/modules/sync-metadata/`.
  - Aceitar `modules_enabled` e `modules_available` tanto como lista de strings
    quanto como objetos `{"slug": ..., "name": ...}`.
  - Não sobrescrever `tech_stack.summary` com descrição genérica do repositório
    quando ausente no payload.
- **Motor de PDF:** usar Gotenberg (Chromium) para CSS Paged Media — sem
  WeasyPrint. Manter textos/condições de pagamento configuráveis via `.env` com
  fallback limpo.

## 6. Regras Específicas — WordPress / PHP (`vettryx-wp-core` e submódulos)

- **Cabeçalhos obrigatórios:** todo plugin/submódulo deve declarar
  `Plugin Name`, `Version`, `Requires at least`, `Requires PHP`,
  `Author: VETTRYX Tech`, `Text Domain` e `Vettryx Icon`.
- **Segurança WordPress:** verificar capacidade
  (`current_user_can('manage_options')` ou equivalente) e `nonce`
  (`wp_verify_nonce` / `check_ajax_referer`) em todos os handlers
  administrativos/POST/AJAX, sanitizar entradas via Settings API (com callback
  explícito) e escapar saídas.
- **Auto-update OTA:**
  - Usar parâmetro `module` (não `module_slug`) em
    `GET /api/v1/releases/check/`.
  - Usar `Accept: */*` no download autenticado em
    `GET /api/v1/releases/<id>/download/`.
  - Validação criptográfica obrigatória de SHA-256 e proteção contra *Zip Slip*
    antes de extrair qualquer pacote.
  - Não manter nem empacotar código legado (`vendor/plugin-update-checker`,
    `PucFactory`, `api.vettryx.com.br`).
- **Distribuição:** clientes nunca instalam código direto da `main`; usam apenas
  o `.zip` compilado da aba Releases / VETTRYX Hub.

## 7. Segurança, Autenticação e Segredos

- Carregue configurações sensíveis e de ambiente por variáveis de ambiente,
  incluindo banco de dados, `SECRET_KEY`, credenciais da Hub e `DEBUG`.
- Nunca expor, logar ou commitar valores reais de `.env`, senhas, tokens, chaves
  privadas ou PATs.
- **Workflows GitHub Actions:** nunca referenciar `secrets.*` diretamente em
  expressões `if:` (mapear sempre em `env:`).
- **Política de senhas e contas:**
  - Mínimo de 12 caracteres, maiúscula, minúscula, número e símbolo
    (`PCIPasswordComplexityValidator`).
  - Histórico de senhas bloqueando reutilização das últimas 4–5 senhas
    (`PasswordHistory`).
  - 2FA (`django-two-factor-auth` / TOTP) e Passkeys (WebAuthn).
  - Onboarding **Zero-Knowledge**: convite por link único com expiração ou senha
    temporária de uso único com troca obrigatória no 1º login
    (`must_change_password=True` / `ForcePasswordChangeMiddleware`).
  - Trava anti-lockout: impedir desativar a própria conta ou remover privilégios
    do último superusuário ativo.
  - Alteração de `email`/`username` em `/account/profile/` exige senha atual
    (`current_password`).
  - Telemetria e erro 500 reportados de forma não-bloqueante, preservando
    diagnóstico via `logger.exception()`.

## 8. Fluxo de Trabalho

- **Um passo de cada vez:** validar e confirmar o fechamento de um repositório
  antes de avançar para o próximo.
