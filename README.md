# Tema Omniteca para GLPI 11

Tema personalizado baseado na identidade visual oficial da Omniteca com o slogan "Presente em tudo".

## 🎨 Características

- ✅ Cores oficiais da Omniteca (#FF6B35)
- ✅ Logo com símbolo personalizado
- ✅ Padrão geométrico de fundo inspirado no wallpaper
- ✅ Paleta de cores vibrante (peach, yellow, mint)
- ✅ Interface dark mode otimizada
- ✅ Totalmente responsivo
- ✅ Animações suaves

## 📦 Instalação com Docker

### Opção 1: Usando volumes no docker-compose.yml

```yaml
version: '3.8'

services:
  glpi:
    image: diouxx/glpi:latest
    container_name: glpi
    ports:
      - "80:80"
    volumes:
      - glpi-data:/var/www/html/glpi
      - ./omniteca-glpi-theme.css:/var/www/html/glpi/public/css/custom.css
    environment:
      - TIMEZONE=America/Sao_Paulo
    depends_on:
      - mysql

  mysql:
    image: mysql:8.0
    container_name: glpi-db
    environment:
      - MYSQL_ROOT_PASSWORD=rootpassword
      - MYSQL_DATABASE=glpidb
      - MYSQL_USER=glpi
      - MYSQL_PASSWORD=glpipassword
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  glpi-data:
  mysql-data:
```

### Opção 2: Copiando manualmente

```bash
# Copiar o arquivo CSS para o container
docker cp omniteca-glpi-theme.css glpi:/var/www/html/glpi/public/css/custom.css

# Ajustar permissões
docker exec glpi chown www-data:www-data /var/www/html/glpi/public/css/custom.css

# Reiniciar container
docker-compose restart
```

## 🚀 Aplicando o tema

1. Pare os containers:
```bash
docker-compose down
```

2. Coloque o arquivo `omniteca-glpi-theme.css` no mesmo diretório do `docker-compose.yml`

3. Certifique-se que o volume está mapeado no `docker-compose.yml`

4. Inicie os containers:
```bash
docker-compose up -d
```

5. Acesse o GLPI e limpe o cache do navegador: `Ctrl + Shift + R`

## 🎯 Verificação

Para verificar se o tema foi aplicado:

```bash
# Verificar se o arquivo existe no container
docker exec glpi ls -la /var/www/html/glpi/public/css/custom.css

# Ver logs do container
docker logs glpi
```

## 🎨 Customizações

### Alterar cores principais

No início do arquivo CSS, você encontrará as variáveis:

```css
:root {
    --omniteca-primary: #FF6B35;
    --omniteca-bg-dark: #1E2F3E;
    /* ... */
}
```

Modifique estes valores para personalizar as cores.

### Modificar o logo

O logo está definido nas linhas do CSS que começam com `#header_logo`. Você pode:

1. Trocar o símbolo '◆' por outro
2. Alterar o texto "omniteca"
3. Modificar o slogan "Presente em tudo"

## 🐛 Resolução de problemas

### CSS não está sendo carregado

1. Verifique se o arquivo está no caminho correto:
```bash
docker exec glpi cat /var/www/html/glpi/public/css/custom.css | head -5
```

2. Limpe o cache do navegador completamente

3. Reinicie o container:
```bash
docker-compose restart
```

### Logo não aparece

O logo é gerado via CSS. Se não aparecer:

1. Verifique se há conflitos com CSS do GLPI
2. Use as ferramentas de desenvolvedor do navegador (F12)
3. Procure por erros no console

### Elementos ainda com fundo branco

Adicione ao final do CSS:

```css
* {
    background-color: var(--omniteca-bg-dark) !important;
}
```

## 📱 Compatibilidade

- ✅ GLPI 11.x
- ✅ Chrome/Edge
- ✅ Firefox
- ✅ Safari
- ✅ Mobile (iOS/Android)

## 📄 Licença

Este tema é fornecido como está, baseado na identidade visual da Omniteca.

## 🤝 Suporte

Para problemas ou dúvidas:
- Verifique se o GLPI está na versão 11
- Confirme que o Docker está funcionando corretamente
- Teste em modo anônimo do navegador para descartar cache

## 📝 Notas

- O arquivo `custom.css` é lido automaticamente pelo GLPI
- Não é necessário ativar o tema na interface do GLPI
- As alterações são aplicadas imediatamente após reiniciar o container
- O tema sobrescreve os estilos padrão do GLPI

---

**Criado com base na identidade visual Omniteca - "Presente em tudo"**
