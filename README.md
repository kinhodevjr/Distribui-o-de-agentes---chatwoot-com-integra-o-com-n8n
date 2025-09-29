# 🔄 Distribuição de Conversas no Chatwoot com n8n + Google Sheets

Este projeto implementa um **sistema de rodízio de agentes (consultores)** para novas conversas no **Chatwoot**, utilizando o **n8n** como orquestrador e o **Google Sheets** como base de controle.  

A ideia é simples:  
- Cada nova conversa recebida no Chatwoot é capturada por um **Webhook**.  
- O fluxo consulta uma planilha no Google Sheets:  
  - Uma aba contém os **agentes ativos**, marcados com uma *checkbox* (presença).  
  - Outra aba mantém o **índice do rodízio**, garantindo que cada novo lead seja direcionado para o próximo consultor disponível.  
- O agente selecionado recebe automaticamente a atribuição da conversa.  
- O índice é atualizado na planilha para que a próxima conversa siga a ordem de distribuição.  

---

## 🚀 Tecnologias utilizadas
- [n8n](https://n8n.io/) – Automação de processos  
- [Chatwoot](https://www.chatwoot.com/) – Plataforma de atendimento omnichannel  
- [Google Sheets](https://www.google.com/sheets/about/) – Controle de agentes e rodízio  

---

## 📂 Estrutura do fluxo
1. **Webhook (Chatwoot → n8n)**  
   Captura o ID da nova conversa aberta.  

2. **Google Sheets (Controle de Agentes)**  
   - Aba **controle_agente** → Lista de consultores com checkbox de presença.  
   - Aba **controle_indice** → Mantém o índice de rodízio.  

3. **Merge & Processamento**  
   Junta os dados da conversa, agentes ativos e índice atual.  

4. **Code Node (JavaScript)**  
   Seleciona o próximo agente no rodízio e prepara os dados para envio.  

5. **HTTP Request → Chatwoot**  
   Atualiza a conversa atribuindo ao agente selecionado.  

6. **Google Sheets Update**  
   Atualiza o índice de rodízio para a próxima distribuição.  

---

## 📊 Exemplo da planilha
- **Aba controle_agente**  
  | agente_id | nome            | status (checkbox) |
  |-----------|-----------------|-------------------|
  | 123       | João Silva      | ✅                |
  | 124       | Maria Oliveira  | ⬜                |
  | 125       | Pedro Almeida   | ✅                |

- **Aba controle_indice**  
  | rodizio |  
  |---------|  
  | 1       |  

---

## ⚙️ Como usar
1. Configure sua conta do **Chatwoot** e crie um token de API.  
2. Clone este repositório e importe o fluxo no **n8n**.  
3. Configure as credenciais do **Google Sheets** e ajuste os IDs das abas.  
4. Teste criando uma nova conversa no Chatwoot → ela será atribuída ao próximo consultor ativo na planilha.  

---

## 📝 Observações
- Apenas agentes com o campo **status = true (checkbox marcada)** entram no rodízio.  
- O índice é incremental e sempre reinicia quando chega ao último agente disponível.  
- Este fluxo pode ser expandido para incluir relatórios, métricas de distribuição e integração com outras plataformas.  

---

## 📌 Licença
Este projeto é de uso interno, mas pode ser adaptado e melhorado livremente.  
