# CodeFlow — Guia para assistentes de IA

## Visão geral do projeto

CodeFlow é uma aplicação **100% client-side** para visualização de arquitetura de repositórios GitHub. Transforma qualquer repo em um grafo interativo (dependências, blast radius, ownership, issues de segurança, padrões de design) direto no navegador, sem instalação e sem backend.

- **Linguagem:** HTML + JavaScript (JSX via Babel-standalone)
- **UI:** React 18 (UMD via CDN)
- **Parsing:** Acorn (JS), tree-sitter + WASM (Python/Java)
- **Visualização:** D3 v7 + D3-Sankey
- **Build:** **não há.** Tudo está em `index.html`, um único arquivo.
- **Autenticação:** apenas No Auth (60 req/h) ou Personal Access Token (5000 req/h). O fluxo GitHub App foi removido intencionalmente — ver seção "Decisões de segurança".

### Estrutura do repositório

```
codeflow/
├── index.html        ← aplicação inteira (HTML + CSS + JSX inline)
├── README.md         ← documentação para usuários
├── CLAUDE.md         ← este arquivo (guia para assistentes)
├── docs/             ← documentação adicional
├── codeflow-social.png
└── screenshot.png
```

### Como rodar localmente

```bash
# abrir direto no navegador
xdg-open index.html

# ou servir via HTTP (recomendado para testar CSP)
python3 -m http.server 8000
# http://localhost:8000
```

Nenhum `npm install`, nenhum `build`, nenhum servidor de dev.

### Origens de dados e fluxo

1. Usuário informa `owner/repo` (ou URL do GitHub) e opcionalmente um PAT.
2. App busca estrutura + conteúdo via `api.github.com`.
3. Parse + análise ocorrem **no browser** (memória).
4. Grafo e insights são renderizados.
5. Fechou a aba → tudo some. Zero persistência (sem `localStorage`, sem cookies, sem telemetria).

## Modelo de ameaça

A app manuseia em memória:
- **GitHub PAT** (com escopo `repo` possivelmente incluindo privados)
- **Código-fonte completo do repo analisado**
- **Lista de vulnerabilidades detectadas** (mapa de exploração pronto)

### Vetores de exfiltração possíveis
1. **CDN comprometida** — principal risco (precedente: polyfill.io, 2024).
2. **Extensão de navegador com permissão ampla** — fora do controle do código.
3. **Instância hospedada por terceiro** — nunca rodar CodeFlow de host não confiável; sempre self-host.

### Garantia estrutural
Nenhuma chamada `fetch`/`XHR`/`WebSocket` para domínios fora de `api.github.com` e `cdn.jsdelivr.net` (WASM). Confirmado por grep exaustivo.

## Controles de segurança aplicados

### 1. Subresource Integrity (SRI) em todos os scripts de CDN

Cada `<script>` externo tem `integrity="sha384-..."`, `crossorigin="anonymous"` e `referrerpolicy="no-referrer"`. Se a CDN entregar um byte diferente, o navegador recusa a execução.

### 2. Content-Security-Policy (meta tag na linha 18)

```
default-src 'none';
script-src 'self' 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval'
           https://cdnjs.cloudflare.com https://cdn.jsdelivr.net;
style-src  'self' 'unsafe-inline' https://fonts.googleapis.com;
font-src   https://fonts.gstatic.com;
img-src    'self' data:;
connect-src https://api.github.com https://cdn.jsdelivr.net;
base-uri   'none';
form-action 'none';
object-src 'none';
manifest-src 'self';
```

A diretiva mais crítica é `connect-src` — transforma qualquer XSS potencial em vandalismo sem exfiltração, porque `fetch` para origens desconhecidas é bloqueado.

### 3. Referrer Policy global

`<meta name="referrer" content="no-referrer">` impede que a URL da página vaze em headers `Referer` para CDNs e fontes.

### 4. Tokens em memória apenas

O PAT fica apenas em variável React state. Nunca é gravado em `localStorage`, cookies ou enviado a qualquer endpoint fora `api.github.com`.

### 5. GitHub App removido intencionalmente

O fluxo `authMethod === 'github_app'` existia antes e foi removido porque:
- Exigia colar uma chave RSA privada PEM no browser para assinar JWTs via `jsrsasign`.
- A chave privada de uma GitHub App permite personificar a App em **todas as instalações** — blast radius desproporcional.
- **Nenhuma capacidade funcional** era desbloqueada vs. PAT: mesmo rate limit (5000/h), mesma leitura, mesma autenticação `Bearer`.
- Fine-grained PATs já oferecem permissão granular por repo, expiração e auditoria — os bullets de "benefícios" do antigo README eram falsos contrastes.

Se alguém pedir para "trazer de volta o modo GitHub App", **não reintroduzir a assinatura de JWT client-side**. A alternativa correta é o usuário gerar o installation token fora do browser (`gh auth token --app` ou via backend próprio) e colar no campo PAT existente — funciona identicamente.

## Regras de manutenção (seguir sempre)

### Ao fazer upgrade de qualquer dependência CDN

1. **Regerar o hash SRI**:
   ```bash
   curl -sSL <URL_NOVA> | openssl dgst -sha384 -binary | openssl base64 -A
   ```
2. Atualizar `integrity="sha384-<novo_hash>"` no `<script>` correspondente.
3. Validar no DevTools: nenhum erro `Failed to find a valid digest`.

### Ao adicionar uma nova origem externa

Se precisar carregar script/estilo/fonte/imagem de novo domínio:
1. Adicionar à diretiva correta da CSP (`script-src`, `style-src`, etc.).
2. Adicionar SRI se for script/stylesheet estático versionado.
3. Avaliar se há caminho de exfiltração via `connect-src` — **nunca** acrescentar domínios arbitrários a `connect-src`.

### Ao adicionar novo `dangerouslySetInnerHTML`

Padrão obrigatório: escapar `&`, `<`, `>` antes de qualquer substituição que introduza HTML. Ver `highlightSyntax()` em `index.html:3452-3498` como referência. Considerar `React.createElement` + `textContent` como alternativa padrão.

### Ao lidar com credenciais

- Não persistir em `localStorage`, `sessionStorage`, `IndexedDB` ou cookies.
- Não logar em `console`.
- Não incluir no objeto de export (`exportJSON`, `exportMarkdown`, etc.).
- Não transmitir para nenhum endpoint além de `api.github.com`.

## O que NÃO fazer

- ❌ Adicionar analytics, telemetria ou error reporting (Sentry, GA, etc.) — quebra a promessa de privacidade e abre vetor de exfiltração.
- ❌ Remover SRI de scripts CDN.
- ❌ Relaxar `connect-src` da CSP.
- ❌ Persistir credenciais.
- ❌ Usar `innerHTML` com conteúdo de arquivo do repo analisado sem escape.
- ❌ Reintroduzir assinatura de JWT GitHub App client-side (ver seção "Decisões de segurança", item 5).
- ❌ Re-adicionar `jsrsasign` ou libs de crypto assimétrica ao bundle — indica que alguém está retornando a um fluxo que manipula chaves privadas no browser.

## Convenções de código

- Estilo "single file" minificado à mão (sem linebreaks em muitos pontos). Não quebrar em múltiplos arquivos sem motivo forte — a promessa "copie 1 arquivo e funciona" é o diferencial.
- Nomes de métodos começam com verbo de ação (`analyze`, `parseUrl`, `openFilePreview`, `highlightSyntax`).
- Evitar abstrações prematuras. Três linhas repetidas > factory abstrata.
- Sem build step. Qualquer syntax moderna JSX passa por Babel-standalone em runtime.

## Referências rápidas de código

| O que | Onde |
|---|---|
| Objeto `GitHub` (fetch + rate limit) | `index.html:2264+` |
| Parser tree-sitter (init + WASM) | `index.html:444-491` |
| Escape HTML + syntax highlight | `index.html:3452-3498` |
| `dangerouslySetInnerHTML` (único uso) | buscar `dangerouslySetInnerHTML` |
| Scan de issues de segurança | buscar `function\s+detectSecurityIssues` ou `Hardcoded Secret` |
| Export JSON/MD/TXT (local apenas) | buscar `exportJSON\|exportMarkdown` |

> Linhas exatas podem mudar com refactors. Use grep semântico (`rg 'dangerouslySetInnerHTML'`) em vez de números literais quando as linhas deixarem de bater.
