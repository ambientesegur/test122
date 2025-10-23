# 🍕 Pizzaria Firenze - Build Estática

## ✅ Site 100% Estático - Pronto para Deploy!

Este pacote contém **APENAS** os arquivos necessários para hospedar o site:

```
📁 static-build/
  ├── 📄 index.html (3 KB)
  ├── 📁 assets/ (CSS + JS otimizados)
  ├── 📁 attached_assets/ (Imagens do cardápio)
  ├── 📄 vercel.json (Config Vercel)
  └── 📄 _redirects (Config Netlify)
```

**Total: 35 arquivos | 6.0 MB**

## 🚀 Como Fazer Deploy

### VERCEL (Recomendado - Grátis)

1. Acesse: https://vercel.com
2. Faça login
3. Clique em **"Add New Project"**
4. Arraste esta pasta ou clique em **"Upload"**
5. Configure:
   - **Framework Preset**: Other
   - **Root Directory**: `./`
   - **Build Command**: (deixe vazio)
   - **Output Directory**: `./`
6. Adicione variável de ambiente:
   - `META_PIXEL_ID` = `1585633925692314`
7. Clique em **"Deploy"**
8. ✅ Pronto! Seu site estará online em ~30 segundos

### NETLIFY (Alternativa Grátis)

1. Acesse: https://netlify.com
2. Arraste esta pasta em **"Sites"**
3. Configure variável:
   - `META_PIXEL_ID` = `1585633925692314`
4. ✅ Deploy automático!

### GITHUB PAGES

1. Suba esta pasta para um repositório GitHub
2. Vá em Settings → Pages
3. Selecione a branch
4. ✅ Deploy!

## 📝 O que Funciona

✅ **Cardápio completo** (todos os produtos)
✅ **Carrinho de compras** (localStorage)
✅ **Meta Pixel** (tracking de conversões)
✅ **Design responsivo** (mobile/desktop)
✅ **Imagens otimizadas**
✅ **100% funcional** sem backend

## ⚙️ Variável de Ambiente

Não esqueça de adicionar em qualquer plataforma:

```
META_PIXEL_ID=1585633925692314
```

## 🌐 Após o Deploy

Teste seu site:
- ✅ Navegação por categorias
- ✅ Adicionar itens ao carrinho
- ✅ Meta Pixel (use Facebook Pixel Helper)
- ✅ Imagens carregando

## 💡 Diferenças do Ambiente de Desenvolvimento

- **Localização**: Sempre mostra "Rio Bonito - RJ" (sem backend)
- **Carrinho**: Salvo no navegador (não persiste entre dispositivos)
- **Produtos**: Estáticos (hardcoded)

Tudo isso é NORMAL para um site estático e funciona perfeitamente!

---

**Build criada**: 23/10/2025 | **Sem erros** | **Pronta para produção**
