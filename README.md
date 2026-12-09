# Maridotec — página de simulação

Página estática de teste. Abra `index.html` e clique em **Iniciar atendimento**.

## Configuração

A página usa `window.MARIDOTEC_PLATFORM_URL` quando definida; em execução local assume `http://localhost:5173`. Para hospedar publicamente, defina o endereço HTTPS da plataforma antes do script principal, por exemplo:

```html
<script>window.MARIDOTEC_PLATFORM_URL = 'https://SEU_DOMINIO_DA_PLATAFORMA';</script>
```

O link público da página **não autentica** nenhum usuário. O acesso é individualizado pelo desafio OTP de WhatsApp processado pela API da plataforma. Não armazene chaves de WhatsGW neste repositório.

A plataforma e o site devem ser publicados/configurados separadamente.
