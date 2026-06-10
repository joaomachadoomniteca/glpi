# 🚀 Guia Rápido de Instalação - Tema Omniteca GLPI

## ⚡ Instalação em 5 Minutos

### 1️⃣ Baixe os arquivos

Você precisa de 3 arquivos:
- `docker-compose.yml`
- `omniteca-glpi-theme.css`
- `README.md` (opcional)

### 2️⃣ Organize os arquivos

```
seu-projeto/
├── docker-compose.yml
├── omniteca-glpi-theme.css
└── README.md
```

### 3️⃣ Inicie o GLPI

```bash
# Entre na pasta do projeto
cd seu-projeto

# Inicie os containers
docker-compose up -d

# Aguarde ~30 segundos para o MySQL inicializar
```

### 4️⃣ Acesse e configure

1. Abra o navegador: `http://localhost`
2. Clique em "Configurar" ou "Setup"
3. Siga o assistente de instalação:
   - **Idioma**: Português (Brasil)
   - **Servidor de BD**: `mysql`
   - **Usuário BD**: `glpi_user`
   - **Senha BD**: `glpi_password_2024`
   - **Nome do BD**: `glpidb`

### 5️⃣ Primeiro acesso

**Credenciais padrão do GLPI:**
- **Super Admin**: `glpi` / `glpi`
- **Admin**: `tech` / `tech`  
- **Técnico**: `normal` / `normal`
- **Post-only**: `post-only` / `postonly`

⚠️ **IMPORTANTE**: Altere as senhas padrão imediatamente!

---

## 🎨 O Tema Já Está Aplicado!

O tema Omniteca é carregado automaticamente. Se não ver as mudanças:

1. Limpe o cache: `Ctrl + Shift + R`
2. Tente em uma aba anônima
3. Verifique se o CSS foi carregado:
   ```bash
   docker exec glpi-omniteca ls -la /var/www/html/glpi/public/css/custom.css
   ```

---

## 🛠️ Comandos Úteis

```bash
# Ver status
docker-compose ps

# Ver logs
docker-compose logs -f glpi

# Parar containers
docker-compose down

# Reiniciar
docker-compose restart

# Entrar no container
docker exec -it glpi-omniteca bash
```

---

## 🎯 Verificação Rápida

✅ GLPI rodando: http://localhost  
✅ phpMyAdmin: http://localhost:8080  
✅ Tema Omniteca aplicado: Veja o logo laranja no topo  
✅ MySQL funcionando: `docker-compose logs mysql`

---

## ❗ Problemas Comuns

### Porta 80 já em uso
```bash
# Mude a porta no docker-compose.yml
ports:
  - "8000:80"  # Use 8000 ou outra porta
```

### MySQL não inicia
```bash
# Verifique os logs
docker-compose logs mysql

# Aguarde mais tempo (1-2 minutos)
docker-compose ps
```

### CSS não carrega
```bash
# Copie manualmente
docker cp omniteca-glpi-theme.css glpi-omniteca:/var/www/html/glpi/public/css/custom.css

# Ajuste permissões
docker exec glpi-omniteca chown www-data:www-data /var/www/html/glpi/public/css/custom.css

# Reinicie
docker-compose restart
```

---

## 🔒 Segurança

Após a instalação:

1. ✅ Altere todas as senhas padrão
2. ✅ Mude as senhas do MySQL no `docker-compose.yml`
3. ✅ Remova o usuário `glpi` após criar um admin
4. ✅ Configure SSL/HTTPS se for produção
5. ✅ Configure backups automáticos

---

## 💾 Backup Rápido

```bash
# Backup do banco de dados
docker exec glpi-mysql mysqldump -u root -pglpi_root_password_2024 glpidb > backup.sql

# Backup dos arquivos
docker cp glpi-omniteca:/var/www/html/glpi/files ./backup-files

# Backup do tema (se modificado)
docker cp glpi-omniteca:/var/www/html/glpi/public/css/custom.css ./backup-theme.css
```

---

## 📞 Precisa de Ajuda?

1. Verifique os logs: `docker-compose logs -f`
2. Teste em modo anônimo do navegador
3. Confirme que o Docker está rodando: `docker ps`
4. Verifique a versão do GLPI: Deve ser 11.x

---

**🎉 Pronto! Seu GLPI com tema Omniteca está funcionando!**

*"Presente em tudo" - Omniteca*
