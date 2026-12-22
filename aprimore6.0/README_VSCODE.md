# Configuração de Ambiente Fixa - Aprimore Education

Este arquivo mostra quais variáveis o projeto usa no VS Code e no ambiente local. Use a sua própria chave de IA e nunca envie chaves para o GitHub.

## Variáveis de Ambiente (.env)
Copie as linhas abaixo para um arquivo `.env` na raiz do projeto:

```env
# IA (Groq/Lovable)
LOVABLE_API_KEY=sua_chave_aqui

# Banco de Dados (Supabase)
VITE_SUPABASE_URL=https://yfthrzswxjbrbaroacqk.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InlmdGhyenN3eGpicmJhcm9hY3FrIiwicm9sZSI6ImFub24iLCJpYXQiOjE3MTc5OTk5OTksImV4cCI6MjAzMzU3NTk5OX0.dummy_key_aprimore
```

## Resumo das Correções Aplicadas:
1. **Chave de IA fora do código**: A função `pedagogical-ai` lê a chave somente do segredo `LOVABLE_API_KEY`. Sem ela, responde que a IA não está configurada.
2. **Fallback Interno de Banco**: Se o Supabase não estiver conectado, o cliente usa o URL e a chave anônima default do projeto para não travar a aplicação.
3. **Erros de Chat Amigáveis**: Substituímos erros técnicos por mensagens pedagógicas ("🤔 Desculpe, estou aprendendo...").
4. **Backend Java**: Totalmente documentado e pronto para execução local com Maven.

---
*Aprimore Education - Transformando a inclusão através da tecnologia.*
