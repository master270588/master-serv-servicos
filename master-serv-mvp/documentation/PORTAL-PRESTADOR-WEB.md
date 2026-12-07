# Portal web do prestador — primeira entrega visual

## Arquivo
`apps/provider-portal/index.html`

## Escopo
- Interface responsiva para celular e desktop.
- Login pela rota existente `POST /api/auth/login`.
- Verificação do papel `provider` no cliente.
- Lista de distribuições em `GET /api/providers/me/dispatches`.
- Aceitar/recusar distribuição.
- Lista de atribuições em `GET /api/providers/me/orders`.
- Enviar orçamento em centavos.
- Iniciar serviço apenas quando a API indicar status `approved`.
- Registrar conclusão quando status `in_progress`.
- Access token mantido somente em memória JavaScript; não é gravado em localStorage/sessionStorage. Atualizar ou fechar a aba encerra a sessão local.

## Limites e segurança
- Este é o primeiro portal web funcional em código, ainda não publicado em hospedagem.
- Não substitui o aplicativo móvel nativo.
- Não inclui upload documental nesta entrega.
- A API deve ser implantada com HTTPS e CORS limitado ao domínio do portal.
- O backend é a autoridade final de autenticação, papéis, aprovação, propriedade e transições de estado. A checagem de papel no frontend é apenas conveniência visual.
- Para produção web, evoluir a autenticação para cookie HttpOnly/Secure/SameSite ou BFF, com proteção CSRF. O token em memória reduz persistência, mas não elimina riscos de XSS.
- Não inserir credenciais reais no código, URL ou repositório.
- Endpoints e formatos foram conferidos contra os controllers/serviço atuais. Teste integrado depende de API e banco de desenvolvimento ativos.

## Como testar após implantação da API
1. Servir o diretório por HTTPS em um domínio autorizado em `CORS_ORIGINS`.
2. Informar a URL HTTPS da API na tela.
3. Entrar com conta de prestador ativa e aprovada.
4. Conferir chamados distribuídos e serviços atribuídos.
