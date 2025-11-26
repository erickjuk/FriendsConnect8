# Friends Connect - Landing Page

Landing page completa e responsiva para o Friends Connect, uma plataforma de relacionamento com inteligência artificial.

## 📁 Estrutura de Arquivos

```
friends-connect-landing/
├── index.html          # Página HTML principal
├── styles.css          # Estilos CSS
├── script.js           # JavaScript interativo
├── README.md           # Este arquivo
└── assets/             # Imagens e recursos (opcional)
```

## 🚀 Características

### Design
- ✅ Totalmente responsivo (mobile, tablet, desktop)
- ✅ Design moderno com gradientes
- ✅ Animações suaves
- ✅ Interface intuitiva

### Seções
1. **Navbar** - Navegação fixa com links rápidos
2. **Hero** - Seção de destaque com CTA
3. **Features** - 6 recursos principais
4. **How It Works** - 6 passos do processo
5. **Technology** - Stack tecnológico
6. **App Preview** - Link para aplicação
7. **Code** - Exemplos de código com abas
8. **Contact** - Informações de contato
9. **Footer** - Rodapé com links

## 🎨 Cores e Temas

### Paleta de Cores
- **Primária**: `#7c3aed` (Roxo)
- **Secundária**: `#ec4899` (Rosa)
- **Accent**: `#06b6d4` (Ciano)
- **Dark**: `#0f172a` (Azul escuro)
- **Light**: `#f8fafc` (Branco)

### Gradientes
- Hero: `linear-gradient(135deg, #0f172a 0%, #1e293b 100%)`
- Botões: `linear-gradient(135deg, #7c3aed, #ec4899)`

## 📱 Responsividade

### Breakpoints
- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: < 768px
- **Small Mobile**: < 480px

## 🔧 Instalação

### Opção 1: Arquivo Local
1. Baixe os arquivos
2. Abra `index.html` no navegador

### Opção 2: Servidor Local
```bash
# Python 3
python -m http.server 8000

# Node.js (http-server)
npm install -g http-server
http-server

# PHP
php -S localhost:8000
```

Acesse: `http://localhost:8000`

### Opção 3: Deploy Online

#### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/seu-usuario/friends-connect-landing.git
git push -u origin main
```

Ative GitHub Pages nas configurações do repositório.

#### Netlify
```bash
npm install -g netlify-cli
netlify deploy
```

#### Vercel
```bash
npm install -g vercel
vercel
```

## 🎯 Customização

### Alterar Cores
Edite as variáveis CSS em `styles.css`:

```css
:root {
    --primary: #7c3aed;
    --secondary: #ec4899;
    --accent: #06b6d4;
    /* ... */
}
```

### Alterar Conteúdo
Edite o arquivo `index.html`:

```html
<h2>Seu Título Aqui</h2>
<p>Sua descrição aqui</p>
```

### Adicionar Imagens
1. Crie pasta `assets/images/`
2. Adicione suas imagens
3. Referencie no HTML:

```html
<img src="assets/images/seu-arquivo.jpg" alt="Descrição">
```

## 📊 SEO

### Meta Tags Importantes
```html
<meta name="description" content="Descrição do site">
<meta name="keywords" content="relacionamento, IA, matching">
<meta name="author" content="Seu Nome">
<meta property="og:title" content="Friends Connect">
<meta property="og:description" content="Descrição">
<meta property="og:image" content="URL da imagem">
```

### Sitemap
Crie `sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://seu-dominio.com/</loc>
    <lastmod>2025-11-26</lastmod>
    <priority>1.0</priority>
  </url>
</urlset>
```

### robots.txt
Crie `robots.txt`:

```
User-agent: *
Allow: /
Disallow: /admin/

Sitemap: https://seu-dominio.com/sitemap.xml
```

## 🔒 Segurança

### HTTPS
Sempre use HTTPS em produção.

### Content Security Policy
```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self' 'unsafe-inline'">
```

### X-UA-Compatible
```html
<meta http-equiv="X-UA-Compatible" content="IE=edge">
```

## ⚡ Performance

### Otimizações Implementadas
- ✅ CSS minificado
- ✅ JavaScript otimizado
- ✅ Lazy loading de imagens
- ✅ Animações com CSS (não JavaScript)
- ✅ Cache de recursos

### Melhorias Futuras
- [ ] Minificar CSS e JS
- [ ] Comprimir imagens
- [ ] Implementar Service Worker
- [ ] Adicionar PWA manifest

## 📈 Analytics

### Google Analytics
```javascript
gtag('event', 'button_click', {
    'button_text': 'Click aqui',
    'button_url': 'https://...'
});
```

### Eventos Rastreados
- Cliques em botões
- Navegação entre seções
- Envio de formulários
- Tempo na página

## 🧪 Testes

### Validação HTML
```bash
# Usando validador online
https://validator.w3.org/
```

### Validação CSS
```bash
# Usando validador online
https://jigsaw.w3.org/css-validator/
```

### Teste de Responsividade
```bash
# Chrome DevTools
F12 → Toggle device toolbar (Ctrl+Shift+M)
```

### Teste de Performance
```bash
# Google PageSpeed Insights
https://pagespeed.web.dev/
```

## 🐛 Troubleshooting

### Problema: Estilos não carregam
**Solução**: Verifique se `styles.css` está no mesmo diretório

### Problema: JavaScript não funciona
**Solução**: Verifique se `script.js` está no mesmo diretório

### Problema: Imagens não aparecem
**Solução**: Verifique o caminho relativo das imagens

### Problema: Links não funcionam
**Solução**: Verifique se os IDs das seções existem

## 📞 Suporte

Para dúvidas ou sugestões:
- 📧 Email: support@friendsconnect.com
- 🐙 GitHub: https://github.com/friendsconnect
- 🐦 Twitter: @friendsconnect

## 📄 Licença

Este projeto está sob a licença MIT. Veja LICENSE para detalhes.

## 👨‍💻 Desenvolvido por

Desenvolvido com ❤️ usando HTML, CSS e JavaScript puro.

---

**Versão**: 1.0.0  
**Última atualização**: Novembro 2025
