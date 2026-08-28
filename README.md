<div align="center">

<h1>João Vitor – Dev Portfolio</h1>

<p>Portfólio pessoal desenvolvido com React e TailwindCSS, com suporte a modo claro/escuro e tradução PT/EN.</p>

<a href="https://github.com/JoaoVGomees/portfolio-react">
  <img src="https://img.shields.io/badge/status-em%20desenvolvimento-purple?style=flat-square" />
</a>
<a href="https://github.com/JoaoVGomees/portfolio-react/commits/main">
  <img src="https://img.shields.io/github/last-commit/JoaoVGomees/portfolio-react?style=flat-square&color=7e22ce" />
</a>
<img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/TailwindCSS-3-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white" />

</div>

---

## 📋 Sobre o projeto

Portfolio pessoal desenvolvido do zero com foco em design minimalista, tipografia elegante e boa experiência em qualquer dispositivo. O projeto foi construído sem templates ou frameworks de UI — apenas React, TailwindCSS e boas práticas de componentização.

## ✨ Funcionalidades

- 🌗 **Modo claro e escuro** — alternância com persistência em `localStorage`
- 🌐 **Internacionalização (i18n)** — suporte a Português 🇧🇷 e Inglês 🇬🇧 com persistência
- 📱 **Responsivo** — adaptado para mobile, tablet e desktop
- 🎞️ **Animações de scroll** — elementos aparecem suavemente com `IntersectionObserver`
- 🔗 **Navegação suave** — scroll entre seções com navbar fixa e blur ao rolar

## 🗂️ Seções

| Seção | Descrição |
|---|---|
| **Hero** | Apresentação com nome, stack de tecnologias e botões de ação |
| **Sobre** | Trajetória, soft skills e estatísticas |
| **Stack** | Tecnologias organizadas por categoria |
| **Projetos** | Projetos em destaque com tags e links |
| **Experiência** | Timeline de formação e experiência profissional |
| **Contato** | Links para e-mail, LinkedIn e GitHub |

## 🛠️ Tecnologias

- **[React 18](https://react.dev/)** — biblioteca de UI
- **[Vite 5](https://vitejs.dev/)** — bundler e dev server
- **[TailwindCSS 3](https://tailwindcss.com/)** — estilização utilitária
- **[Playfair Display](https://fonts.google.com/specimen/Playfair+Display)** — tipografia de display
- **[DM Sans](https://fonts.google.com/specimen/DM+Sans)** — tipografia de corpo

## 🚀 Rodando localmente

**Pré-requisitos:** Node.js 18+

```bash
# Clone o repositório
git clone https://github.com/JoaoVGomees/portfolio-react.git

# Acesse a pasta
cd portfolio-react

# Instale as dependências
npm install

# Inicie o servidor de desenvolvimento
npm run dev
```

Acesse **http://localhost:5173** no navegador.

## 📁 Estrutura do projeto

```
src/
├── components/
│   ├── Navbar.jsx       # Navbar fixa com toggle de tema e idioma
│   ├── Hero.jsx         # Seção inicial com grid de tecnologias
│   ├── Sobre.jsx        # Sobre mim com stats e soft skills
│   ├── Stack.jsx        # Cards de tecnologias por categoria
│   ├── Projetos.jsx     # Cards de projetos em destaque
│   ├── Experiencia.jsx  # Timeline de experiência e formação
│   └── Contato.jsx      # Links de contato
├── hooks/
│   └── useScrollReveal.js  # Hook de animação por scroll
├── i18n/
│   ├── LangContext.jsx     # Contexto de idioma
│   └── translations.js     # Textos em PT e EN
├── App.jsx              # Componente raiz com provider de idioma
├── main.jsx             # Entry point
└── index.css            # Estilos globais e classes de reveal
```

## 📬 Contato

<a href="mailto:joao@joaovgomes.com.br">joao@joaovgomes.com.br</a> •
<a href="https://linkedin.com/in/joaovgomees">LinkedIn</a> •
<a href="https://github.com/JoaoVGomees">GitHub</a>

---

<div align="center">
  <sub>Feito por <a href="https://github.com/JoaoVGomees">João Vitor Gomes Pereira</a></sub>
</div>
