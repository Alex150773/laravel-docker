# Laravel com Docker + Nginx

Este repositório fornece um ambiente mínimo para rodar uma aplicação Laravel usando Docker (PHP-FPM), Nginx e MySQL.

## 🚀 Como usar

1. Suba (ou reconstrua) os contêineres:
   ```bash
   docker compose up -d
   # se mudou algo no Dockerfile ou quer forçar rebuild:
   docker compose up -d --build
   ```

2. O composer container cria o projeto Laravel automaticamente na pasta `src/`. Se a pasta `src/` não existir, ela será criada pelo processo de build.

3. Acesse a aplicação em: `http://127.0.0.1:8000`

   - Observação: se você estiver usando um **devcontainer/remote** (VS Code remoto, Codespace, etc.), encaminhe a porta `8000` para o seu host (veja seção abaixo). Em alguns cenários `localhost` pode não apontar para o contêiner sem o forwarding.

4. Caso precise gerar a `APP_KEY` manualmente ou executar comandos artisan:
   ```bash
   docker compose exec app php artisan key:generate
   docker compose exec app php artisan migrate --seed
   ```

5. Instalar dependências (se necessário):
   ```bash
   docker compose exec app composer install
   ```

6. Ajustar permissões (se ocorrerem erros de escrita):
   ```bash
   docker compose exec app chown -R www-data:www-data storage bootstrap/cache
   docker compose exec app chmod -R 775 storage bootstrap/cache
   ```

## 🧱 Serviços incluídos

- `app` → PHP-FPM 8.2 (build a partir do `Dockerfile`)
- `web` → Nginx (expondo a porta `80` para `8000` do host)
- `db` → MySQL 8.0 (porta do host: `3307` por padrão)
- `composer` → container que cria/instala o projeto Laravel em `src/`

## ⚠️ Acesso via VS Code Remote / Devcontainer

- Se estiver usando um ambiente remoto (devcontainer / Codespace / SSH remote), abra o painel de Port Forwarding do VS Code e encaminhe a porta `8000` para o host. Assim você poderá abrir `http://127.0.0.1:8000` no navegador local.
- Alternativa: usar o painel "Ports" e clicar em "Forward Port" para a porta `8000`.

## 📁 Estrutura

- `src/` → código da aplicação Laravel (gerado automaticamente pelo serviço `composer`)
- `nginx/default.conf` → configuração do Nginx (mapeada para `/etc/nginx/conf.d/default.conf`)

## Depuração rápida

- Verificar status dos containers:
  ```bash
  docker compose ps
  ```
- Ver logs (últimas 200 linhas):
  ```bash
  docker compose logs --tail=200
  ```
- Ver logs em tempo real:
  ```bash
  docker compose logs -f
  ```

## Notas finais

- Se o navegador retornar `ERR_CONNECTION_REFUSED`, tente `curl -I http://127.0.0.1:8000` no seu host; se isso responder `200 OK`, verifique se há proxy/firewall ou se a porta `8000` está encaminhada corretamente no seu ambiente remoto.
- Removi a chave `version` do `docker-compose.yml` porque o Docker Compose moderno ignora essa chave e gera aviso.

Se quiser, eu posso:
- Encaminhar a porta no VS Code (se você estiver no Codespace/devcontainer), ou
- Rodar `nginx -t` dentro do container `web` e colocar logs ao vivo aqui.

