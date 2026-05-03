# 🛒 Mercado Livre Clone - Front-end

Este é um projeto de estudo que recria a interface principal do Mercado Livre, focando em **responsividade**, manipulação de dados com **JavaScript** e estilização com **CSS Grid**.

## 🚀 Funcionalidades

* **Busca em Tempo Real:** Filtre a lista de produtos dinamicamente através da barra de pesquisa.
* **Grid Personalizado:** Layout estruturado em 3 colunas fixas no desktop para manter a identidade visual original.
* **Efeitos Visuais:** Cards com animações de hover (levitação) e zoom suave nas imagens dos produtos.
* **Renderização Dinâmica:** Os produtos são gerados automaticamente a partir de um array de objetos no JavaScript, facilitando a escalabilidade.

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica.
* **CSS3:** Flexbox, CSS Grid, Media Queries e animações de transição.
* **JavaScript (ES6):** Métodos de array (`map`, `filter`), manipulação do DOM e eventos.
* **Font Awesome:** Ícones para a interface.

## 📸 Demonstração

> [!TIP]
> [Adicione aqui o link ou o caminho da imagem do seu projeto]

## 🧠 Desafios Técnicos e Aprendizados

Um dos principais desafios foi manter a estrutura de **3 colunas fixas** sem comprometer a visualização em telas menores. A solução aplicada envolveu:
1. O uso de `grid-template-columns: repeat(3, 1fr)` para a estrutura principal.
2. Aplicação de `object-fit: cover` nas imagens para evitar espaços vazios (vácuos) nos cards.
3. Media Queries estratégicas para reorganizar o layout em 2 ou 1 coluna conforme a largura da tela diminui.

## 💻 Como rodar o projeto

1. Faça o download ou clone este repositório.
2. Certifique-se de que os arquivos `index.html`, `styles.css` e `scripts.js` estão na mesma pasta.
3. Abra o arquivo `index.html` em seu navegador.

---
## 🙋‍♀️ Autora

Desenvolvido por **Patricia Developer** 🚀  
🔗 [GitHub](https://github.com/Patricia-Silva1)
link do projeto 🔗 [Projeto](https://site-mercado-livre-desenvolvido.vercel.app/)
