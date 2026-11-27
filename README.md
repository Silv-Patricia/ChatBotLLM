# 🤖 ChatBot com IA (Groq)

Este projeto é uma interface de chat inspirada em assistentes de IA modernos, que conversa com um modelo de linguagem por meio da API da **Groq**. O usuário informa sua chave de API, cria várias conversas, troca mensagens com a IA e organiza o histórico em uma barra lateral, tudo direto no navegador e sem back-end.

Foi desenvolvido como prática de **JavaScript puro** com **Bootstrap 5**, com foco em consumo de API, gerenciamento de estado no front-end e construção de uma interface de chat completa.

---

## 🚀 Tecnologias e Conceitos Aplicados

O projeto foi construído com **HTML5, CSS3 e JavaScript puros**, usando apenas bibliotecas de interface e de renderização via CDN. Os principais destaques são:

* **Consumo de API com `fetch` e `async/await`:** As mensagens são enviadas por `POST` para o endpoint de chat completions da [Groq](https://groq.com/) (modelo `openai/gpt-oss-20b`), com o cabeçalho `Authorization: Bearer`. O tratamento de erros usa `try/catch/finally` e exibe a mensagem retornada pela API.
* **Contexto da conversa:** Todo o histórico da conversa atual é enviado a cada requisição, permitindo que a IA responda considerando o que já foi dito.
* **Múltiplas conversas com `Map`:** Cada conversa tem um identificador, um título e uma lista de mensagens, guardados em uma estrutura `Map`. É possível alternar entre conversas pela barra lateral.
* **Renomear e excluir conversas:** Um menu de opções (dropdown) em cada item abre modais do Bootstrap, com confirmação antes de excluir e suporte à tecla `Enter` para salvar o novo nome.
* **Renderização de Markdown:** As respostas da IA passam pela biblioteca [marked](https://marked.js.org/), com estilos próprios para títulos, listas, tabelas e blocos de código.
* **Atalhos de teclado:** `Enter` envia a mensagem e `Shift + Enter` insere uma quebra de linha.
* **Feedback visual:** Indicador de carregamento ("A IA está digitando...") enquanto a resposta é gerada e rolagem automática para a última mensagem.
* **Tema claro e escuro:** Alternância por um *toggle switch* feito com CSS e um checkbox, com a preferência salva no `localStorage` e restaurada ao reabrir a página.
* **Variáveis CSS (Custom Properties):** A paleta de cores, fontes e sombras fica centralizada no `:root`, e o modo escuro redefine essas variáveis em `body.dark-mode`, inclusive para os componentes do Bootstrap.
* **Barra lateral retrátil e responsiva:** O menu lateral pode ser fechado e reaberto, e em telas pequenas ele ocupa a tela inteira.
* **Ícones e layout com Bootstrap:** Uso do Grid, Flexbox utilitário, modais, dropdowns e do [Bootstrap Icons](https://icons.getbootstrap.com/).
* **Tipografia com Google Fonts:** Uso de *Montserrat* nos títulos e *Inter* no corpo do texto.

---

## 🔑 Chave da API

Para conversar com a IA, é necessário ter uma chave de API da Groq, que pode ser criada no [console da Groq](https://console.groq.com/). A chave é digitada no campo **Chave da API (Bearer)**, na barra lateral.

> A chave **não é salva** em nenhum lugar (nem no código, nem no `localStorage`). Ela fica apenas no campo da página e é enviada diretamente do navegador para a API da Groq. Ao recarregar a página, é preciso digitá-la novamente.

---

## ⚠️ Observações

* As conversas ficam guardadas apenas na memória da página, então **são perdidas ao recarregar ou fechar o navegador**. Somente a preferência de tema é salva.
* Se a requisição falhar (chave inválida, sem internet, limite da API etc.), o chat mostra uma mensagem de erro e a pergunta não entra no histórico enviado à IA.

---

## 📂 Estrutura de Arquivos

* `index.html`: Estrutura da página, com a barra lateral (chave da API e histórico), a área do chat, o campo de mensagem e os modais de renomear e excluir.
* `style.css`: Estilização completa, incluindo variáveis de cor, tema escuro, balões de mensagem, Markdown e ajustes responsivos.
* `script.js`: Lógica da aplicação (conversas, envio de mensagens, chamada à API, modais e tema).

---

## 📖 Como visualizar o projeto?

👉 [Clique aqui para acessar o ChatBot](https://valdirneto34.github.io/Projeto-ChatBot/)

---

## 🛠️ Como rodar localmente?

1. Clone este repositório em sua máquina:
   ```bash
   git clone https://github.com/valdirneto34/Projeto-ChatBot
   ```
2. Abra o arquivo `index.html` no navegador. Não é necessário instalar nada, apenas ter conexão com a internet (para a API e para as bibliotecas via CDN).
3. Informe sua chave da API da Groq na barra lateral e comece a conversar.

---

## 📸 Screenshots do Projeto
   <p align="center">
        <strong>☀️ Tema Claro</strong><br>
        <img src="assets/screenshots/tema-claro.png" width="700" alt="ChatBot no tema claro, com a barra lateral de conversas e uma troca de mensagens com a IA">
    </p>
   <p align="center">
        <strong>🌙 Tema Escuro</strong><br>
        <img src="assets/screenshots/tema-escuro.png" width="700" alt="ChatBot no tema escuro, com a barra lateral de conversas e uma troca de mensagens com a IA">
    </p>