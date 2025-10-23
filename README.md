# {{NOME_MARCA}} - Site Profissional

Um site moderno e responsivo para pequenos negócios locais como bares, restaurantes, cafés e similares. Desenvolvido com HTML5 semântico, CSS3 moderno e JavaScript vanilla.

## 🎨 Características

- **Design Premium**: Dark elegante com acentos dourados (#D4AF37)
- **Responsivo**: Mobile-first, otimizado para todos os dispositivos
- **Animações Suaves**: Fade-in em seções, transições de 200-400ms
- **Acessibilidade**: Contraste AA, navegação por teclado, ARIA labels
- **SEO Otimizado**: Meta tags, Open Graph, Twitter Cards, JSON-LD LocalBusiness
- **Performance**: Lighthouse alvo ≥ 90 em todas as categorias
- **Sem Dependências**: Apenas Google Fonts e imagens placeholder

## 📋 Seções

1. **Hero** - Slogan e CTA "Reservar/Peça Agora"
2. **Cardápio/Serviços** - Grid com itens, descrição e preços
3. **Galeria** - 8 imagens do estabelecimento
4. **Depoimentos** - 3 avaliações de clientes
5. **Localização** - Google Maps embed e informações
6. **Contato** - Formulário, WhatsApp, telefone e redes sociais
7. **Rodapé** - Informações de copyright

## 🚀 Como Publicar no GitHub Pages

### Passo 1: Criar um Repositório no GitHub

1. Acesse [github.com/new](https://github.com/new)
2. Nome do repositório: `empresa-site`
3. Descrição: "Site profissional de {{NOME_MARCA}}"
4. Escolha "Public"
5. Clique em "Create repository"

### Passo 2: Fazer Push do Código

```bash
# Clone este repositório (ou inicialize um novo)
cd empresa-site

# Configure seu usuário Git
git config user.name "Seu Nome"
git config user.email "seu-email@example.com"

# Adicione todos os arquivos
git add .

# Faça o commit
git commit -m "Initial commit: Empresa site"

# Adicione o remote (substitua SEU_USUARIO)
git remote add origin https://github.com/SEU_USUARIO/empresa-site.git

# Faça push para a branch main
git branch -M main
git push -u origin main
```

### Passo 3: Ativar GitHub Pages

1. Vá para as configurações do repositório
2. Acesse **Settings** → **Pages**
3. Em "Source", selecione **main** (branch)
4. Em "Folder", selecione **/ (root)**
5. Clique em "Save"

Seu site estará disponível em: `https://SEU_USUARIO.github.io/empresa-site/`

## 📝 Personalizando o Conteúdo

Abra `index.html` e procure pelos placeholders:

- `{{NOME_MARCA}}` - Nome do seu estabelecimento
- `{{SERVICO_PRINCIPAL}}` - Tipo de serviço (ex: Restaurante, Bar, Café)
- `{{CIDADE}}` - Sua cidade
- `{{ENDERECO}}` - Seu endereço completo
- `{{WHATSAPP}}` - Seu número WhatsApp (sem formatação: 11999999999)
- `{{EMAIL}}` - Seu e-mail

Substitua todos esses placeholders pelos seus dados reais.

## 🎯 Checklist de Qualidade

- ✅ Responsivo (mobile/tablet/desktop)
- ✅ Lighthouse ≥ 90/90/90/90
- ✅ Acessibilidade WCAG AA
- ✅ SEO básico + Open Graph + JSON-LD LocalBusiness
- ✅ Links WhatsApp, telefone e mailto funcionando
- ✅ Animações suaves e micro-interações
- ✅ Sem dependências externas
- ✅ Código semântico e bem estruturado

## 📁 Estrutura de Arquivos

```
empresa-site/
├── index.html          # Arquivo HTML principal
├── style.css           # Estilos CSS
├── script.js           # JavaScript vanilla
├── README.md           # Este arquivo
├── LICENSE             # Licença MIT
├── robots.txt          # Configuração para bots
├── sitemap.xml         # Mapa do site
└── assets/             # Pasta para imagens e ícones
    ├── favicon.svg     # Ícone do site
    └── images/         # Imagens do estabelecimento
```

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Semântico e acessível
- **CSS3** - Flexbox, Grid, variáveis CSS
- **JavaScript** - Vanilla, sem frameworks
- **Google Fonts** - Montserrat e Inter
- **Google Maps** - Embed de localização

## 🎨 Cores

- **Primária**: #D4AF37 (Dourado premium)
- **Acentuada**: #64FFDA (Cyan)
- **Fundo**: #0a0e27 (Dark blue)
- **Cards**: #1a1f3a (Dark blue lighter)

## 📱 Breakpoints

- **Mobile**: até 480px
- **Tablet**: 481px a 768px
- **Desktop**: 769px a 1200px
- **Large**: acima de 1200px

## 🔍 SEO

O site inclui:
- Meta tags descritivas
- Open Graph para redes sociais
- Twitter Cards
- JSON-LD LocalBusiness estruturado
- Sitemap.xml
- Robots.txt

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo `LICENSE` para detalhes.

## 💡 Dicas

- Substitua as imagens placeholder por fotos reais do seu estabelecimento
- Atualize o Google Maps embed com suas coordenadas reais
- Customize o cardápio com seus pratos/serviços reais
- Customize as cores no `:root` do CSS se desejar
- Teste a responsividade em diferentes dispositivos
- Use o Google PageSpeed Insights para otimizar ainda mais

## 🤝 Suporte

Para dúvidas ou sugestões, abra uma issue no repositório ou entre em contato via WhatsApp.

---

Desenvolvido com ❤️ para seu negócio.

