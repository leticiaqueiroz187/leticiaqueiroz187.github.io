# LETÍCIA.DEV — Portfólio Interativo (DevSecOps, Back-end & Cloud)

Portfólio pessoal de **Letícia de Aguiar Queiroz** (`@leticiaqueiroz187`), graduanda em Análise e Desenvolvimento de Sistemas (Faci Wyden — Belém/PA), focado em Engenharia Back-end, Cloud e Segurança Aplicada (DevSecOps).

## Estrutura do Repositório

```text
├── .github/
│   └── workflows/
│       └── security.yml   # Esteira DevSecOps (Gitleaks + Trivy)
├── index.html             # Aplicação completa (UI, Terminal CachyOS anti-XSS, Modais & Web3Forms)
└── README.md              # Documentação técnica e guia de deploy
```

## Camadas de Segurança Aplicadas

1. **Content Security Policy (CSP) & Referrer-Policy:** Cabeçalhos restritivos no `<head>` limitando origens permitidas de scripts, estilos, fontes e conexões (`https://api.web3forms.com`).
2. **Terminal Interativo Blindado contra XSS:** O shell simulado (`leticia@cachyos ~$`) utiliza exclusivamente `document.createElement` e `textContent` para renderizar comandos e saídas, bloqueando qualquer injeção HTML/JS.
3. **Formulário Protegido (Web3Forms):** Integrado com `access_key` pública, campo honeypot oculto (`botcheck`) e suporte a *Allowed Domains* no painel do Web3Forms.
4. **CI/CD Security Gate (GitHub Actions):** Execução automática do **Gitleaks** (detecção de segredos no histórico Git) e **Trivy** (scan de vulnerabilidades `HIGH` e `CRITICAL` e má-configurações) a cada `push`/`pull_request` e toda segunda-feira às 03:00 UTC.

## Como Publicar no GitHub Pages

1. Crie o repositório `leticiaqueiroz187.github.io` (ou outro nome de sua preferência) na conta `@leticiaqueiroz187`.
2. Suba os arquivos mantendo a estrutura exata acima (`index.html`, `README.md` e `.github/workflows/security.yml`).
3. Acesse **Settings > Pages** no repositório, selecione a branch `main` (`/root`) e salve.
4. No painel do **Web3Forms**, adicione o domínio publicado (ex.: `leticiaqueiroz187.github.io`) em **Allowed Domains** para restringir o uso da sua `access_key`.