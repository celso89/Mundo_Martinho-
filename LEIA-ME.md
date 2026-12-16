# Mundo Martinho — guia rápido
Site: https://mundo-martinho.vercel.app · Painel: `/admin.html`

## Estrutura
- `index.html` — site completo (tema claro/escuro, QR da marca, orçamento com WhatsApp protegido)
- `admin.html` — painel privado (serviços, portfólio, feedbacks, pré-visualização PT/EN)
- `config.json`, `services.json`, `portfolio.json`, `feedbacks.json` — conteúdo de reserva (o painel tem prioridade)
- `imagens/` serviços · `portfolio/` projetos · `feedbacks/` prints · `1.webp`, `2.webp` anúncios
- `supabase-config.js` + `supabase-schema.sql` — base de dados (não alterados)

## Como atualizar
Entre em `/admin.html`, escolha a secção, **+ Adicionar**, preencha, veja a **Pré-visualização** e toque **Guardar e publicar**.

## WhatsApp protegido
O botão só aparece com: 1 serviço, nome, número válido e descrição (mín. 10 letras). Evita mensagens de curiosos.

## QR Code
Gerado no site com a marca, no tema atual (claro/escuro), apontando para `siteUrl` em `config.json`. Se mudar de domínio, altere só essa linha.

## Configurar o painel (Supabase)

### 1. Criar o projeto Supabase
1. Entre em https://supabase.com/ e crie um projeto.
2. Abra **Project Settings → API** (ou Connect) e copie a **Project URL** e a chave **anon / publishable**.
3. Não use a chave `service_role` no site, no painel ou no GitHub.

### 2. Criar a única conta administradora
1. No Supabase, abra **Authentication → Users → Add user**.
2. Crie o teu email e uma palavra-passe forte.
3. Copie o UUID desse utilizador.

### 3. Criar tabelas e regras de segurança
1. Abra **SQL Editor → New query**.
2. Em `supabase-schema.sql`, O UUID do administrador já foi preenchido neste pacote. Não é necessário substituí-lo.
3. Execute o SQL completo.

O SQL cria `mm_services`, `mm_portfolio`, `mm_feedbacks`, o bucket `mm-public` e as políticas RLS. A leitura é pública porque os conteúdos são apresentados no site; só o UUID do administrador pode inserir, editar ou apagar.

### 4. Configurar o site
`supabase-config.js` já está configurado com a URL, chave pública e UUID fornecidos. Nunca publique `service_role`, senha do banco ou tokens privados.

### 5. Publicar
Envie os ficheiros atualizados para a raiz do GitHub e aguarde a Vercel.
- Site: `https://mundo-martinho.vercel.app/`
- Painel: `https://mundo-martinho.vercel.app/admin.html`

Entre com a conta criada no passo 2.

### 6. Utilização
No painel, escolha Serviços, Portfólio ou Feedbacks e use **Adicionar**. Pode carregar imagens diretamente; serão guardadas no bucket Supabase `mm-public`.

O site consulta primeiro o Supabase. Se não estiver configurado, falhar ou a tabela estiver vazia, mantém os JSON atuais como alternativa. O SQL também importa os quatro serviços e os dois projetos que já estavam no ZIP, sem duplicá-los se o script for executado novamente. Os feedbacks começam vazios, conforme o ficheiro original.


## Segurança
Ative MFA no Supabase. A proteção real do painel é Auth + RLS. Nunca publique a chave `service_role`.


## Novidades (V2)
- **Anúncios** agora são editáveis no painel (aba *Anúncios*): tipo (novidade/evento/oferta), destaque, botão, data e "esconder depois de".
- **Ocultar / Duplicar** em anúncios, serviços e portfólio, sem apagar.
- **Feedbacks de clientes**: o site tem o botão *Deixar o meu feedback*. Fica **pendente** até aprovar na aba *Feedbacks* (Aprovar / Rejeitar). Com o painel aberto recebe alerta em tempo real (som, aviso e contador no título).
- **Importante:** volte a executar o `supabase-schema.sql` completo no SQL Editor (é seguro repetir) para ativar tudo.
