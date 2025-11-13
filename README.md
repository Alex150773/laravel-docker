# Laravel com Docker + Nginx

Este ambiente roda Laravel usando Docker, PHP-FPM, MySQL e Nginx.

## 🚀 Como usar

1. Suba os containers:
   ```bash
   docker compose up -d
   ```

2. O Laravel será instalado automaticamente na pasta `src/`.

3. Acesse o app em: [http://localhost:8000](http://localhost:8000)

4. Gere a chave da aplicação:
   ```bash
   docker compose exec app php artisan key:generate
   ```

## 🧱 Serviços

- **App** → PHP-FPM 8.2
- **Web** → Nginx
- **DB** → MySQL 8.0
- **Composer** → instala Laravel automaticamente

## 📁 Estrutura

- `src/` → Código Laravel
- `nginx/default.conf` → Configuração do servidor web
