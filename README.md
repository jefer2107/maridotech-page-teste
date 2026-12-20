# Maridotec — página de simulação

## Teste local

1. Inicie a API em `http://localhost:5080` e o frontend em `http://localhost:5173`.
2. Abra `index.html` e clique em **Iniciar atendimento**.
3. A API recebe `GET /api/client/auth/start` e abre o WhatsApp com a mensagem preenchida.
4. Envie a mensagem sem alterar o código. Com o webhook do WhatsGW configurado, abra o link recebido no mesmo navegador que iniciou o atendimento.

## Configuração

O botão usa a API local por padrão. Para publicar, defina `window.MARIDOTEC_PLATFORM_URL` antes do script principal com a origem HTTPS que atende a rota `/api/client/auth/start`. A página acrescenta o caminho automaticamente.

Mantenha as credenciais do WhatsGW apenas no servidor.
