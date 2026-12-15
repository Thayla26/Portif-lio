# Portfólio · Thayla Lavinia

Meu portfólio pessoal, feito com React. Nele apresento quem eu sou, o que estou estudando, como falar comigo e os projetos que tenho no GitHub.

**🌐 Site no ar:** https://portif-lio-2wdf.netlify.app
**💻 Repositório:** https://github.com/Thayla26/portfolio-react

---

## O que o site tem

- Quatro páginas: **Início**, **Sobre**, **Projetos** e **Contato**, mais uma página 404.
- **Projetos em tempo real:** a lista vem da API do GitHub, sem eu precisar atualizar nada na mão.
- **Tema claro e escuro**, com a escolha salva no navegador.
- **Responsivo:** funciona em celular, tablet e computador.

## Como ficou

**No computador**

![Início no computador](docs/desktop-home.png)
![Sobre no computador](docs/desktop-sobre.png)
![Contato no computador](docs/desktop-contato.png)

**No celular**

<img src="docs/mobile-home.png" width="220" alt="Início no celular"> <img src="docs/mobile-sobre.png" width="220" alt="Sobre no celular"> <img src="docs/mobile-contato.png" width="220" alt="Contato no celular">

**Tema claro**

<img src="docs/desktop-tema-claro.png" width="480" alt="Tema claro no computador"> <img src="docs/mobile-tema-claro.png" width="170" alt="Tema claro no celular">

## Tecnologias

React 19, React Router 7, Tailwind CSS 3, Vite, ESLint e a API REST do GitHub. Publicado na Netlify.

## Como o código está organizado

```
src/
├── components/   Button, Card, Header, Footer, Layout e ThemeToggle
├── pages/        Home, About, Projects, Contact e NotFound
├── services/     api.js, onde ficam as chamadas à API
├── contexts/     ThemeContext, que guarda o tema
├── hooks/        useFetch e useTheme
├── App.jsx       rotas
└── main.jsx      ponto de entrada
```

Cada pasta tem uma função: as **páginas** montam as telas, os **componentes** são peças reaproveitáveis, os **serviços** falam com a API, o **contexto** guarda o estado global e os **hooks** guardam lógica que se repete.

## Rodando no seu computador

Precisa do [Node.js](https://nodejs.org) (versão LTS).

```bash
git clone https://github.com/Thayla26/portfolio-react.git
cd portfolio-react
npm install
npm run dev
```

Depois abra o endereço que aparecer no terminal (geralmente `http://localhost:5173`). Ele só funciona enquanto o `npm run dev` estiver rodando.

Outros comandos: `npm run build` (gera a versão de produção), `npm run preview` (testa essa versão) e `npm run lint` (verifica o código).

## Publicação

O site está publicado na **Netlify**, com o comando de build `npm run build` e a pasta de saída `dist`.

Para que links como `/projetos` não deem erro 404 ao recarregar a página, todas as rotas são redirecionadas para o `index.html`. Isso é feito pelo arquivo `public/_redirects`, que contém a regra `/* /index.html 200`, e o React Router decide qual página mostrar.

## O que eu verifiquei

- `npm run lint` e `npm run build` rodam sem erros
- O site publicado abre pelo link, sem login
- Link direto para `/contato` abre normalmente
- Navegação testada em tela de computador e de celular
- Tema claro e escuro funcionando e mantido ao recarregar

## Por que documentar e publicar um projeto?

**Qual o impacto de ter um projeto documentado e publicado no seu portfólio? Por que o README é a primeira coisa que um recrutador lê?**

Um projeto publicado prova que funciona. Qualquer pessoa abre o link e usa, e isso mostra que consigo fazer o ciclo inteiro: planejar, programar, testar e colocar no ar. Publicar também me ensinou coisas que só aparecem na prática, como o redirecionamento das rotas e o teste em produção.

A documentação mostra como eu me comunico. Um bom README explica o que o projeto faz, como rodar e por que as decisões foram tomadas. Em equipe, outras pessoas precisam entender o meu código, então escrever com clareza faz parte do trabalho de quem desenvolve.

O README é lido primeiro porque aparece na página inicial do repositório, antes de qualquer código. Quem avalia muitos perfis tem pouco tempo e quer saber rápido o que é o projeto, se está no ar e se a pessoa explica bem o que fez. Um repositório sem README parece abandonado, mesmo que o código seja bom.

## Contato

Thayla Lavinia · [LinkedIn](https://www.linkedin.com/in/thayla-santos-0515933b6) · [GitHub](https://github.com/Thayla26) · slaviniasantos8@gmail.com
