# Painel do Vendedor Mercado Livre — Fase 1 (Base)

Instalação, login com o Mercado Livre (OAuth) e renovação automática do token, rodando no XAMPP.
As próximas fases (coleta, diagnóstico, margem, plano de ação) entram em cima desta base.

## Requisitos
- Windows com XAMPP (PHP 8.1 ou superior, Apache e MySQL)
- Extensões do PHP ativas: `curl`, `pdo_mysql`, `openssl`, `mbstring` (no XAMPP já vêm ativas)
- Uma conta de vendedor no Mercado Livre

## 1. Criar o app no Mercado Livre
1. Acesse https://developers.mercadolivre.com.br e entre com a conta de vendedor.
2. Crie um aplicativo (“Criar aplicativo”).
3. **URL de redirecionamento:** `https://localhost/meu-sistema/public/callback.php`
   (o XAMPP já atende em `https://localhost`; o navegador vai avisar do certificado, é normal).
4. **Permissões (escopos):** marque **Leitura**, **Escrita** e **Acesso offline** (`offline_access`).
   Sem o acesso offline o Mercado Livre não entrega o refresh token e o painel não consegue renovar a conexão sozinho.
   A escrita só será usada nas ações com 1 clique, mais adiante.
5. Anote o **App ID** e a **Secret Key**.

> Os nomes dos campos e telas do portal podem mudar. O que importa: App ID, Secret Key,
> URL de redirecionamento idêntica à do painel e permissão de leitura/escrita.

## 2. Instalar no XAMPP
1. Copie a pasta `meu-sistema` para `C:\xampp\htdocs\`.
2. No XAMPP Control Panel, ligue **Apache** e **MySQL**.
3. Abra `http://localhost/meu-sistema/public/instalar.php`.
4. Preencha App ID, Secret Key e a URL de redirecionamento (a mesma do app). Banco: `root`, senha vazia.
5. Clique em **Preparar banco e tabelas**.

## 3. Conectar a conta
1. Abra `http://localhost/meu-sistema/public/conectar.php` e clique em **Abrir login do Mercado Livre**.
2. Autorize o acesso.
3. Se a página do painel abrir, a conexão conclui sozinha. Se aparecer erro ou aviso de certificado, copie o
   **endereço completo da barra do navegador** (tem `code=TG-...`) e cole no campo do painel.
   O código vale poucos minutos e só funciona uma vez.
4. Em **Testar conexão** você vê: leitura da API, total de anúncios, permissões e validade do token.

## 4. Manter o token vivo (opcional)
O token vale 6 horas e é renovado sozinho sempre que o painel usa a API. Para manter a conexão viva mesmo sem
abrir o painel, agende no **Agendador de Tarefas do Windows** (a cada 3 horas):

```
C:\xampp\php\php.exe C:\xampp\htdocs\meu-sistema\cron\renovar_token.php
```

## Segurança
- Páginas só abrem em `localhost`; acessos de outras máquinas ou por túnel (ngrok/Cloudflare) são recusados.
  A exceção é `callback.php`, que exige um `state` gerado pelo painel.
- Tokens ficam criptografados no banco (AES-256-GCM); a chave fica em `config/app.key`. Faça backup dessa chave
  junto com o banco: sem ela, é preciso reconectar a conta.
- `config/`, `src/`, `database/`, `logs/` e `cron/` têm `.htaccess` bloqueando acesso pelo navegador.
- Nunca compartilhe `config/config.php` nem `config/app.key`.
- Logs ficam em `logs/` com tokens e segredos mascarados.

## Problemas comuns
| Sintoma | Causa e solução |
|---|---|
| `SSL certificate problem` | Baixe https://curl.se/ca/cacert.pem, salve em `C:\xampp\php\extras\ssl\cacert.pem` e coloque esse caminho em `ml.ca_bundle` no `config.php`. |
| `invalid_grant` ao colar o código | Código expirado ou já usado. Gere um link novo em Conectar conta. |
| `redirect_uri` recusada | A URL do `config.php` precisa ser idêntica à cadastrada no app (inclusive `https` e barra final). |
| `invalid_client` | App ID ou Secret errados em `config/config.php`. |
| “Reconecte a conta” | A autorização foi revogada ou o refresh token foi invalidado. Desconecte e conecte de novo. |
| Erro de banco | MySQL desligado no XAMPP, ou usuário/senha do `config.php` incorretos. |

## Estrutura
```
config/    config.example.php (modelo), config.php e app.key (criados na instalação)
database/  001_base.sql (próximas fases entram como 002_*.sql etc.)
src/       Api/ (HTTP, OAuth, tokens, cliente), Support/ (config, banco, criptografia, log)
public/    páginas do painel
cron/      renovar_token.php
logs/      arquivos de log
```
