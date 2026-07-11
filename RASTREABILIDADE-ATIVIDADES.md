# Rastreabilidade — Projeto Final LPS-SSDLC

**Equipe:** Gabriela Lustosa Soares · Pedro Henrique Lopes · Vitor Henrique Pachinski · Raphael Anderson Schelian  
**Curso:** Desenvolvimento Seguro · PUC / Sicredi Planalto das Águas · 2026  
**Artefato principal:** [`LPS-SSDLC-PROJETO-FINAL.html`](./LPS-SSDLC-PROJETO-FINAL.html)

Este documento mapeia **onde** cada conceito, parte ou prática das atividades anteriores foi **reaplicado e referenciado** no projeto final unificado.

---

## 1. Fontes de entrada analisadas

| Arquivo | Conteúdo aproveitado |
|---|---|
| `Atividade 1 - Vitor, Raphael, Gabriela, Pedro.pdf` | Ciclo de vida: Planejamento, Design, Implementação, Testes, Deploy, Manutenção + riscos |
| `Atividade 2 - Vitor, Raphael, Gabriela, Pedro.pdf` | Injection · OWASP · prevenção no SSDLC · prepared statements · SonarLint |
| `Atividades 04-07 - …pdf` / `Gerenciar Credênciais - …pdf` | Keyring · cofre do SO · fluxo de segredos · considerações cloud/Vault |
| `Atividade 09 Estudo de Caso.pdf` | 4 casos: IDOR, senha fraca, erro sensível, sessão pós-logout |
| Slide *Linha de Processo de Software* (Projeto do Módulo) | LPS/SSDLC com ≥6 subetapas, atividades, ferramentas, artefatos, referências + mapa visual |

---

## 2. Diretrizes do projeto final (slide) → onde estão no HTML

| Requisito do slide | Onde no HTML |
|---|---|
| Construir LPS de desenvolvimento seguro | Seção `#lps` — fluxo Análise → Design → Desenvolvimento → Teste → Monitoramento |
| Etapas: Análise, Design, Desenvolvimento, Teste, Monitoramento | Pills `.pill` + painéis `#stage-1` … `#stage-5` |
| ≥ 6 subetapas por etapa | Cards `.sticky` em cada `#stage-N` (6 subetapas) |
| Atividades / técnicas / ferramentas / artefatos | Texto dos cards + `.note` (ferramentas e artefatos) |
| Referenciar ISO, CWE, OWASP, NIST etc. | Chips do hero + `#refs` + badges nos labs |
| Desenho gráfico / mapa mental estilo visual | UI Excalidraw (fonte manuscrita, post-its, bordas irregulares, grid pontilhado) |

---

## 3. Mapa Atividade 1 → Projeto Final

A Atividade 1 descreveu o processo “clássico” com riscos. No projeto final isso foi **elevado a SSDLC** (segurança em cada etapa).

| Etapa Atividade 1 | Subitens originais (resumo) | Reaplicação no HTML |
|---|---|---|
| **1. Planejamento e Requisitos** | Solicitação, coleta de requisitos, planejamento de fluxo/tarefas + riscos de escopo | `#stage-1` (1.1 Solicitação & domínio, 1.6 Plano & RACI) |
| **2. Design e Prototipação** | Arquitetura, UI/UX, contratos de API + riscos de acoplamento | `#stage-2` (2.1 Arquitetura, 2.5 Contratos de API) + variação cripto |
| **3. Implementação** | Ambiente, arquitetura de código, features, CI, erros/segurança/performance, docs, prep. testes | `#stage-3` completo (secrets, anti-injection, auth, LGPD, CVE, review) |
| **4. Testes** | Unitário/integração, funcional/regressão, performance/segurança | `#stage-4` (SAST/DAST/auth/privacidade/pentest) |
| **5. Deploy** | Definição de ambiente seguro + realização do deploy | *Fora do escopo deste entregável* (etapa Implantação removida) |
| **6. Manutenção** | Bugs, melhorias, **atualizações de segurança** | `#stage-5` Monitoramento (CVEs/patches, change control, incidentes, KPIs) |

**Riscos da Atividade 1 reaproveitados como motivação de controles**
- Exposição de segredos no repositório → Keyring / Vault (`#credenciais`, stage 3.1)
- Validações insuficientes / vulnerabilidades → Labs + stage 3.2 / 4.x
- Exploração de vulnerabilidades na manutenção → stage 5.2

---

## 4. Mapa Atividade 2 (Injection) → Projeto Final

| Conceito da Atividade 2 | Onde foi reaplicado |
|---|---|
| Falha escolhida: **Injection** | Lab `#lab-inj` + stage 1.2/1.3/3.2 |
| OWASP (Injeção / A03) | Texto do lab + chips OWASP |
| Evitar na **Etapa de Requisitos**: não confiar em input; privilégio mínimo | `#stage-1` itens 1.2 e 1.3 |
| Evitar na **Implementação**: sanitizar, ORM, query builders, não concatenar SQL | `#stage-3` item 3.2 + lab seguro |
| **SonarLint / SAST** na IDE | Mencionado em 3.2 e 4.2 |
| Prepared statements / métodos nativos | Demo “SQL fixo + parâmetro” em `#runOk` |
| Contraste inseguro vs seguro | `#runBad` (concatenação) vs `#runOk` (parametrizado) |
| CWE relacionada | CWE-89 referenciada no título do lab |

**Código HTML correspondente**
- Funções dos botões `#runBad` / `#runOk` no `<script>` final
- Dataset fictício `USERS` (sem backend — seguro para demo educacional)

---

## 5. Mapa Atividades 3–6 / Gerenciar Credenciais (Keyring) → Projeto Final

| Conceito do PDF Keyring | Onde foi reaplicado |
|---|---|
| Objetivo: credenciais de DB fora do código / Git | Seção `#credenciais` + stage 3.1 |
| O que é Keyring (abstração do cofre do SO) | Texto explicativo + tabela de backends |
| Backends: macOS Keychain, Windows Credential Manager, Linux Secret Service | Tabela em `#credenciais` |
| `set_password` / `get_password` | Snippet Python de referência + demo de cofre em memória |
| Solução adotada no projeto da equipe | Narrativa da seção + botões Salvar/Usar/Limpar |
| Vantagens (fora do VCS, crypto do SO, menos vazamento em logs) | Notas da seção + mascaramento `***` na “conexão” |
| Produção containerizada → Vault / Secrets Manager | `.note` “Produção (containers)” em `#credenciais` |
| `.env` só local + `.gitignore` | Mencionado em stage 3.1 e texto Keyring |
| Não logar credenciais | Demo mascara senha; lab de erros reforça CWE-209 |
| Complementa prepared statements + HTTPS | Encadeado com Atividade 2 e stages 2.3 / 3.2 |

**Importante (segurança do artefato HTML)**  
O browser **não** acessa o Keychain real. A demo usa cofre **em memória da página** apenas para ensinar o fluxo — alinhado à própria ressalva do PDF sobre limites do Keyring.

---

## 6. Mapa Atividade 9 (Estudos de Caso) → Projeto Final

| Caso | Problema | OWASP | CWE | Lab / controle no HTML |
|---|---|---|---|---|
| **1 Controle de acesso** | Aluno altera ID na URL e vê dados de outro | A01 Broken Access Control | CWE-639, CWE-285 | `#lab-idor` — botões inseguro vs seguro (403) |
| **2 Senha fraca** | Aceita `123456`; sem limite de tentativas | A07 Authentication Failures | CWE-521, CWE-307 | `#lab-pwd` — política forte + lockout 5 falhas / 15s |
| **3 Mensagem de erro** | Vaza host DB, tabelas, stack | A05 Security Misconfiguration | CWE-209 | `#lab-err` — erro técnico vs mensagem genérica + correlation id |
| **4 Sessão** | Após logout, “Voltar” ainda mostra área restrita | A07 / A01 | CWE-613 | `#lab-sess` — revogação de token + bloqueio do “Voltar” |

| Pergunta típica do estudo de caso | Onde aparece no projeto final |
|---|---|
| Tipo de teste (pentest, SAST, black-box, auth…) | Textos ao lado dos labs + `#stage-4` |
| Impacto usuário/organização / LGPD | Casos 1 e 4 → menções LGPD nos stages 1.4, 5.5 e tabela `#casos` |
| Resultado esperado em sistema seguro | Coluna/caixa “Resultado esperado” em cada lab + tabela `#casos` |

---

## 7. Práticas de desenvolvimento seguro aplicadas **no próprio HTML**

Além de *documentar* segurança, o artefato aplica controles no código gerado:

| Prática | Implementação |
|---|---|
| Content-Security-Policy | Meta CSP restringindo `default-src`, `connect-src 'none'`, etc. |
| Escape de saída (anti-XSS) | Função `esc()` antes de `innerHTML` com dados de input |
| Sem backend / sem exfiltração | `connect-src 'none'`; dados só em memória |
| Autocomplete consciente | `autocomplete="off"` / `new-password` onde cabe |
| Mensagens genéricas de auth | Login demo não revela se usuário existe |
| Segredo não permanece no campo | Após “Salvar no cofre”, limpa o input da senha |
| Referrer policy | `no-referrer` |
| Separação UI vs log | Lab CWE-209 com correlation id |

---

## 8. Matriz rápida “origem → âncora HTML”

| Origem | Âncora / ID |
|---|---|
| Atividade 1 – visão do ciclo | `#lps`, `#stage-1` … `#stage-5` |
| Atividade 2 – Injection | `#labs` → `#lab-inj`, `#stage-3` 3.2 |
| Keyring / Ativ. 3–6 | `#credenciais`, `#stage-3` 3.1 |
| Atividade 9 – Caso 1 | `#lab-idor`, `#casos` |
| Atividade 9 – Caso 2 | `#lab-pwd`, `#casos` |
| Atividade 9 – Caso 3 | `#lab-err`, `#casos` |
| Atividade 9 – Caso 4 | `#lab-sess`, `#casos` |
| Slide LPS / SSDLC | `#lps`, `#refs`, estilo Excalidraw global |
| Referências normativas | `#refs` |

---

## 9. Como entregar

1. Abrir `LPS-SSDLC-PROJETO-FINAL.html` no navegador (Chrome/Edge/Firefox).  
2. Percorrer as etapas da LPS e executar os labs.  
3. Anexar este Markdown (`RASTREABILIDADE-ATIVIDADES.md`) no ZIP.  
4. Opcional: Imprimir → Salvar como PDF (botão no topo do HTML).

---

## 10. Conclusão

O projeto final **não substitui** as atividades anteriores: ele as **compõe** em uma Linha de Processo de Software Seguro única, com:

- rastreabilidade Atividade → etapa SSDLC → controle → CWE/OWASP;
- demonstração executável dos casos críticos (Injection, IDOR, senha, erro, sessão, segredos);
- formato visual Excalidraw exigido para comunicação do mapa da LPS.
