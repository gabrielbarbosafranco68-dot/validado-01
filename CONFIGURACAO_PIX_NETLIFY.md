# 🔧 Configuração PIX - Netlify

## 📋 Variáveis de Ambiente Necessárias

Para usar a integração com PIX, você precisa adicionar as seguintes variáveis de ambiente no Netlify:

### 1. **REACT_APP_PIX_API_KEY** (Chave Pública)
- Acesse sua conta PagueLink
- Vá para **Integrações** ou **API Settings**
- Copie a **Chave Pública**
- Adicione no Netlify com este nome

### 2. **REACT_APP_PIX_SECRET_KEY** (Chave Secreta)
- Na mesma seção de integrações
- Copie a **Chave Secreta**
- Adicione no Netlify com este nome

## 🚀 Como Adicionar no Netlify

### Método 1: Via Dashboard Netlify

1. Acesse [Netlify Dashboard](https://app.netlify.com)
2. Selecione seu site
3. Vá para **Site Settings** → **Build & Deploy** → **Environment**
4. Clique em **Edit Variables**
5. Adicione as duas variáveis:
   - **Key**: `REACT_APP_PIX_API_KEY` | **Value**: `sua_chave_publica`
   - **Key**: `REACT_APP_PIX_SECRET_KEY` | **Value**: `sua_chave_secreta`
6. Clique em **Save**

### Método 2: Via netlify.toml

Crie um arquivo `netlify.toml` na raiz do projeto:

```toml
[build]
  command = "npm run build"
  publish = "build"

[build.environment]
  REACT_APP_PIX_API_KEY = "sua_chave_publica"
  REACT_APP_PIX_SECRET_KEY = "sua_chave_secreta"
```

⚠️ **Importante**: Não commite as chaves secretas no GitHub! Use apenas o método 1 para produção.

## 📝 Como Funciona a Integração

### Fluxo de Pagamento:

1. **Usuário preenche formulário**
   - Nome Completo
   - CEP
   - Endereço
   - CPF

2. **Clica em "Confirmar e Continuar"**
   - Dados são validados
   - API PIX é acionada

3. **API retorna**
   - QR Code PIX
   - Chave PIX (copia e cola)
   - Data de expiração

4. **Modal exibe**
   - QR Code para escanear
   - Opção de copiar chave PIX
   - Botão para fechar

## 🔍 Estrutura do Arquivo pix-integration.js

```javascript
class PixPayment {
  - constructor()           // Inicializa a classe
  - init()                  // Configura listeners
  - handleFormSubmit()      // Processa envio do formulário
  - getFormData()           // Extrai dados do formulário
  - validateFormData()      // Valida os dados
  - getCartData()           // Obtém dados do carrinho
  - extractCartItems()      // Extrai itens do carrinho
  - calculateTotalAmount()  // Calcula valor total
  - createPixTransaction()  // Cria transação na API
  - displayPixModal()       // Exibe modal com QR Code
  - generateQRImage()       // Gera imagem do QR Code
  - copyToClipboard()       // Copia chave para área de transferência
  - closeDeliveryForm()     // Fecha formulário de entrega
}
```

## 🛠️ Possíveis Adaptações Necessárias

O script tenta detectar automaticamente os dados do carrinho, mas você pode precisar ajustar:

### 1. **Seletores do Carrinho**
Se os itens do carrinho não forem encontrados, edite a função `extractCartItems()`:

```javascript
// Procure por elementos como:
const cartItems = document.querySelectorAll('.seu-seletor-de-item');
```

### 2. **Valor Total do Carrinho**
Se o valor total não for detectado corretamente, edite a função `calculateTotalAmount()`:

```javascript
const totalElement = document.querySelector('.seu-seletor-total');
```

### 3. **Dados Adicionais do Cliente**
Você pode adicionar mais informações no objeto `customer`:

```javascript
customer: {
  name: formData.nome,
  email: "cliente@email.com",  // Adicione email se tiver
  phone: "11999999999",        // Adicione telefone se tiver
  document: { ... },
  address: { ... }
}
```

## 📱 Testando Localmente

Para testar com variáveis de ambiente locais:

### 1. Crie um arquivo `.env.local`:
```
REACT_APP_PIX_API_KEY=sua_chave_publica_teste
REACT_APP_PIX_SECRET_KEY=sua_chave_secreta_teste
```

### 2. Inicie seu servidor local
```bash
npm start  # Se usar React
# ou
python -m http.server 8000  # Se for HTML puro
```

### 3. Teste o fluxo completo

## ⚠️ Segurança

1. **Nunca commite chaves secretas** no repositório Git
2. **Use variáveis de ambiente** do Netlify para produção
3. **Validação de origem**: Considere adicionar validação de CORS
4. **HTTPS obrigatório**: A API PIX requer HTTPS

## 🐛 Troubleshooting

### Erro: "Chaves vazias"
- Verifique se as variáveis estão configuradas no Netlify
- Faça um redeploy do site após adicionar as variáveis

### Erro: "API retorna 401 Unauthorized"
- Verifique se as chaves são válidas
- Confira se estão no formato correto (sem espaços extras)

### Erro: "QR Code não exibe"
- Verifique a resposta da API no console do navegador (F12)
- Confirme se o campo `data.pix.qrcode` está presente

### Erro: "Carrinho não detecta itens"
- Abra o console (F12) e inspecione os elementos
- Atualize os seletores em `extractCartItems()`

## 📞 Suporte

- Documentação PagueLink: https://docs.paguelink.app
- Documentação Netlify: https://docs.netlify.com

---

**Versão**: 1.0  
**Última atualização**: Fevereiro 2026
