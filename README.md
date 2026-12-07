# Catalogo-de-filmes
Projetos para aplicar em prática os conteúdos em aula sobre tabelas e iFrame. Criando um catálogo de filmes com os conteúdos ensinados.


# 🎬 Catálogo de Filmes

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)


## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento front-end, aplicando conceitos fundamentais de estruturação de páginas web, tabelas de dados, incorporação de mídia e acessibilidade. 

Como estudante de Desenvolvimento de Sistemas, meu objetivo com esta aplicação foi consolidar o domínio das tecnologias base da web, construindo uma interface organizada, funcional e acessível sem depender de bibliotecas ou frameworks externos.

---

## 2. O que o Projeto Faz

A aplicação apresenta um **catálogo interativo de lançamentos do cinema**, estruturado de forma tabular para facilitar a leitura e a comparação entre os títulos. Na página, o usuário encontra:

* **Cabeçalho informativo:** Apresentação clara do propósito da página.
* **Catálogo principal:** Tabela estruturada exibindo **cartaz oficial, sinopse completa, trailer incorporado do YouTube, elenco principal, data de estreia e sinopse narrada em áudio** para cada filme (*A Odisseia*, *Socorro!* e *Devoradores de Estrelas*).
* **Seção de Destaque:** Área dedicada na base da página evidenciando o lançamento principal (*Mortal Kombat 2*) com a mesma riqueza de recursos multimídia.

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (arquitetado em camadas: `reset.css`, `design-system.css` e `global.css`)

**Por que construir com base nativa?**
Optei por desenvolver este projeto utilizando exclusivamente HTML5 e CSS3 puros para demonstrar domínio real dos fundamentos da web. Ao evitar frameworks neste estágio, garanto um código leve, de carregamento instantâneo, com zero dependências externas e total controle sobre a cascata de estilos — utilizando variáveis CSS (`Design Tokens`) para manter a consistência visual de cores, tipografia e espaçamentos.

---

## 4. Boas Práticas (HTML Semântico e `aria-label`)

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em mecanismos de busca (SEO) quanto na experiência de usuários que utilizam tecnologias assistivas:

* **HTML Semântico:** Utilizei tags com significado claro (`<header>`, `<table>`, `<thead>`, `<tbody>`, `<th>` e `<td>`) para definir a hierarquia real da informação, substituindo marcações genéricas por estruturas que facilitam a indexação e a manutenção do código.
* **Acessibilidade com `aria-label` e atributos descritivos:** Apliquei o atributo `aria-label` em regiões estratégicas — como o cabeçalho (`<header>`), as tabelas de filmes e os players de `<audio>` — para orientar leitores de tela sobre o contexto de cada bloco. Além disso, todas as imagens possuem textos alternativos (`alt`) descritivos e os `<iframe>` de vídeo contam com títulos específicos para cada trailer.

---

## 5. Como Executar Localmente

Para visualizar e testar o projeto na sua máquina, siga os passos abaixo:

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd NOME-DO-REPOSITORIO
   ```

3. **Abra no Visual Studio Code e execute com o Live Server:**
   * Abra a pasta do projeto no **VS Code**.
   * Caso ainda não tenha a extensão instalada, clique no ícone de **Extensões** na barra lateral esquerda (ou pressione `Ctrl + Shift + X`), pesquise por **Live Server** (desenvolvida por *Ritwick Dey*) e clique em **Install**.
   * Com o arquivo `index.html` (ou `projeto_catalogo.html`) aberto, clique no botão **"Go Live"** no canto inferior direito do VS Code ou clique com o botão direito no código e selecione **"Open with Live Server"**.
   * O projeto será aberto automaticamente no seu navegador padrão.

---

## 6. Contato

Fique à vontade para entrar em contato, trocar experiências ou acompanhar minha evolução na área de tecnologia:

* **GitHub:** [@miguelanselmo-cmd](https://github.com)
