# 🤖 Crypto Automation n8n

Automação criada com **n8n**, **Google Sheets** e **CoinGecko API** para coletar e atualizar automaticamente os preços de criptomoedas (Bitcoin e Ethereum) em uma planilha online.

---

## 📊 Visão geral

Este projeto realiza a coleta automática dos preços das principais criptomoedas usando a **API pública do CoinGecko** e envia os dados diretamente para uma planilha no **Google Sheets**.

O objetivo é demonstrar como o **n8n** pode ser utilizado em **automação de fluxos de dados**, integrando APIs e planilhas sem a necessidade de código complexo.

---

## 🧠 Fluxo de automação

O fluxo contém 4 nós principais:

1. **Schedule Trigger** → Define a frequência da automação (ex: a cada hora)
2. **HTTP Request (CoinGecko API)** → Busca os preços atualizados das criptomoedas
3. **Code Node (JavaScript)** → Formata os dados para envio
4. **Google Sheets (Append)** → Envia as informações para a planilha no Google Sheets

> 🔁 A automação é executada automaticamente conforme o agendamento definido.

---

## 🧩 Tecnologias utilizadas

- 🟩 [n8n](https://n8n.io) – Plataforma de automação visual
- 📊 [Google Sheets](https://sheets.google.com) – Armazenamento e visualização dos dados
- 🌐 [CoinGecko API](https://www.coingecko.com/en/api) – Fonte dos preços de criptomoedas
- 💻 JavaScript – Formatação de dados no nó "Code"

---

## 📂 Estrutura do repositório

📁 crypto-automation-n8n ├── 📄 crypto_automation_public.json   # Fluxo do n8n exportado ├── 📊 crypto_automation_n8n.xlsx      # Planilha com os dados e gráficos ├── 📘 crypto_automation-n8n.pdf       # Visualização do fluxo e resultados ├── 📜 LICENSE                         # Licença MIT └── 🧾 README.md                       # Descrição do projeto

---

## 📈 Resultados

A automação gera dados como:
| Moeda | Preço (USD) | Variação 24h | Data/Hora |
|-------|--------------|---------------|------------|
| Bitcoin | 108902 | 0.32% | 30/10/2025 09:34 |
| Ethereum | 3854.33 | 0.24% | 30/10/2025 09:34 |

E exibe gráficos no Google Sheets mostrando a **variação histórica dos preços**.

---

## ⚙️ Como reproduzir

1. Importe o arquivo `crypto_automation_public.json` no **n8n**
2. Crie uma planilha no **Google Sheets** e configure as colunas:
   - `moeda` | `preço (USD)` | `variação 24h` | `Data/Hora`
3. Substitua o `YOUR_SPREADSHEET_ID_HERE` no fluxo pelo ID da sua planilha
4. Execute o fluxo no n8n
5. Veja os dados atualizando automaticamente 🎉

---

## 🧾 Licença

Distribuído sob a **Licença MIT**.  
Veja o arquivo `LICENSE` para mais detalhes.

---

## ✨ Autor

**Rafael Agra**  
💼 Analista de Dados Jr | Entusiasta em Automação e Inteligência Artificial  
📍 Florianópolis, SC  
🔗 [LinkedIn](https://www.linkedin.com/in/rafaelagra) | [GitHub](https://github.com/rafaelagra)

---

> 💬 *Este projeto faz parte da minha jornada de aprendizado em automação de dados com n8n e Google Sheets. Focado em mostrar o poder da integração de APIs públicas em fluxos automatizados simples e eficientes.*
