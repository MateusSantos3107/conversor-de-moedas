💱 Conversor de Moedas

Aplicação web simples para conversão de valores entre Real (BRL), Dólar (USD) e Euro (EUR) em tempo real, desenvolvida com HTML, CSS e JavaScript puro (sem frameworks ou bibliotecas externas).

✨ Funcionalidades


Conversão de valores de Real para Dólar ou Euro
Atualização dinâmica de nome e ícone da moeda selecionada
Formatação monetária automática de acordo com o padrão de cada país, usando a API Intl.NumberFormat
Interface responsiva e simples


🛠️ Tecnologias utilizadas


HTML5
CSS3
JavaScript (DOM, eventos, Intl.NumberFormat)


                          Como executar o projeto

Não é necessário nenhuma instalação ou dependência. Basta:


Clonar o repositório


bash   git clone https://github.com/seu-usuario/nome-do-repositorio.git


Abrir a pasta do projeto


bash   cd nome-do-repositorio


Abrir o arquivo index.html no navegador (ou usar a extensão Live Server do VS Code)


📂 Estrutura do projeto

📦 conversor-de-moedas
 ┣ 📂 assets
 ┃ ┣ logo-dinheiro.gif
 ┃ ┣ real.png
 ┃ ┣ dolar.png
 ┃ ┣ euro.png
 ┃ ┗ arrow.png
 ┣ index.html
 ┣ style.css
 ┣ scripts.js
 ┗ README.md

📌 Observações

As cotações de Dólar e Euro estão fixas no código (dolarToday e euroToday) para fins didáticos. Uma evolução futura seria integrar com uma API de câmbio em tempo real, como a AwesomeAPI ou a ExchangeRate-API.

🔮 Próximos passos


 Integrar API de cotação em tempo real
 Adicionar tratamento de erros para entradas inválidas
 Adicionar mais moedas (Libra, Peso Argentino, etc.)
 Deploy do projeto (GitHub Pages / Vercel)


👤 Autor

Mateus Santos Araújo
Desenvolvedor Fullstack em formação

LinkedIn • GitHub

📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar como referência de estudo.