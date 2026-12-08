# Vitrine Smart Brasil — Loja com painel e backend

Este projeto é uma base de loja virtual preparada para Vercel + Supabase. Inclui catálogo, sacola, autenticação administrativa, gestão de produtos/pedidos, criação de checkout Mercado Pago por função server-side e adaptador-base para fornecedor.

## O que já existe
- Frontend responsivo em HTML/CSS/JS.
- Supabase Auth para login.
- PostgreSQL para produtos, perfis, integrações e pedidos.
- RLS (Row Level Security) para separar leitura pública e ações administrativas.
- Edge Function `create-payment`: valida itens/preços/estoque no banco e cria preferência do Mercado Pago.
- Edge Function `mp-webhook`: consulta o pagamento na API do Mercado Pago e atualiza o pedido.
- Edge Function `supplier-sync`: base protegida para integração com fornecedor.

## O que depende de suas contas/credenciais
Não há como ativar pagamentos ou sincronizar fornecedor sem contas e credenciais próprias. Você precisará:
1. Criar um projeto no Supabase.
2. Criar uma conta Mercado Pago e credenciais de teste primeiro.
3. Escolher um fornecedor nacional e obter documentação/API ou acesso de integração.
4. Configurar os segredos no Supabase e testar em ambiente de homologação.

Não coloque `service_role`, token do Mercado Pago ou token do fornecedor no `config.js`, GitHub ou frontend.

## Instalação

### 1. Banco e autenticação
1. Crie um projeto em https://supabase.com/.
2. Abra SQL Editor e execute todo o conteúdo de `supabase/schema.sql`.
3. Em Project Settings > API, copie Project URL e `anon`/`publishable` key.
4. Cole os valores em `config.js` nos campos `SUPABASE_URL` e `SUPABASE_ANON_KEY`.
5. Em Authentication > Providers, mantenha Email habilitado. Desative signups públicos depois de criar o administrador, se não quiser cadastro livre.
6. Crie o usuário administrador em Authentication > Users (Add user).
7. No SQL Editor, promova esse usuário, substituindo pelo UUID real exibido no Auth:
   `update public.profiles set role='admin' where id='UUID-DO-USUARIO';`
8. Não compartilhe a senha do administrador.

### 2. Deploy na Vercel
1. Envie `index.html`, `styles.css`, `app.js`, `config.js` e as pastas `supabase` para o GitHub.
2. Importe o repositório em https://vercel.com/new.
3. Framework Preset: Other; Build Command vazio; Output Directory `.`.
4. Faça Deploy. O endereço atual pode ser mantido conectando o projeto/domínio já existente da Vercel. Não crie outro projeto se quiser manter o domínio; atualize o repositório conectado ao projeto atual.

### 3. Funções Supabase
Instale Supabase CLI no computador e faça login. No terminal, dentro da pasta do projeto:
- `supabase link --project-ref SEU_PROJECT_REF`
- `supabase db push` (se preferir migrações; neste pacote o SQL pode ser executado pelo SQL Editor)
- `supabase secrets set MERCADOPAGO_ACCESS_TOKEN=SEU_TOKEN STORE_URL=https://visualsmart.vercel.app`
- `supabase secrets set SUPPLIER_API_URL=https://API-DO-FORNECEDOR SUPPLIER_API_TOKEN=SEU_TOKEN`
- `supabase functions deploy create-payment`
- `supabase functions deploy mp-webhook`
- `supabase functions deploy supplier-sync`

A `SUPABASE_SERVICE_ROLE_KEY` e demais valores de sistema devem ser adicionados somente como secrets conforme a documentação do Supabase. Em projetos Supabase hospedados, a URL e service role key normalmente já estão disponíveis às Edge Functions como variáveis padrão; confira os secrets/variáveis do projeto antes do deploy. Nunca exponha essa chave no navegador.

## Fornecedor: etapa que precisa de escolha
A função `supplier-sync` é um adaptador seguro, não uma integração concluída. Cada fornecedor possui API e regras diferentes. Para finalizar, é necessário o nome do fornecedor e a documentação da API (ou link/arquivo enviado por ele). A partir disso, o adaptador será mapeado para:
- importar catálogo/SKU;
- sincronizar preço e estoque;
- enviar pedido ao fornecedor;
- receber rastreio e atualizações, se a API oferecer esses recursos.

Não anuncie produto nem prometa prazo até confirmar estoque, frete, nota fiscal, política de troca e capacidade de envio direto.

## Pagamentos: importante
A função cria preferência do Checkout Pro e retorna o link de pagamento. Use credenciais de teste primeiro. O webhook incluído é um esqueleto funcional de consulta do pagamento, mas **a validação criptográfica da assinatura do webhook ainda precisa ser implementada e testada conforme a documentação atual do Mercado Pago antes de produção**. Não aceite o status do pagamento enviado pelo navegador como prova de pagamento.

## Segurança e operação
- Habilite MFA para o usuário administrador quando disponível.
- Use senha exclusiva e forte.
- Restrinja criação de contas de cliente se não for necessária.
- Faça teste de compra com valores baixos/credenciais sandbox.
- Configure política de privacidade, termos, frete, trocas, devoluções e dados empresariais antes de vender.
- Este pacote não substitui revisão de segurança, testes de integração nem requisitos legais/fiscais.
