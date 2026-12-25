# Raphael Benevides

**Software Engineering Student @ FIAP · Full Stack Development**

Graduando em **Engenharia de Software pela FIAP** (conclusão prevista em dez/2029) e **tecnólogo em Redes de Computadores pela UNIP**.

Desenvolvo software full stack aplicado ao negócio, com dois sistemas em produção e resultados em vendas e no atendimento a clientes. Utilizo IA generativa como apoio para programar, testar e documentar, com validação dos resultados.

Busco **estágio em desenvolvimento de software ou inteligência artificial**, com interesse em cibersegurança.

📍 São Paulo, SP

---

### Tecnologias

| Área | Uso em projetos | Estudando / cursos |
|---|---|---|
| **Programming Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) |
| **Frameworks** | ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white) |  |
| **Backend & Databases** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Neon](https://img.shields.io/badge/Neon-00E599?style=flat&logo=neon&logoColor=black) ![REST APIs](https://img.shields.io/badge/REST_APIs-555555?style=flat) |  |
| **Testing & Code Quality** | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white) ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white) |  |
| **Cloud & DevOps** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white) ![Hostinger](https://img.shields.io/badge/Hostinger-673DE6?style=flat&logo=hostinger&logoColor=white) | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat) ![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white) |
| **Version Control** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white) |  |
| **Design & Applied AI** | ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white) ![UX/UI](https://img.shields.io/badge/UX%2FUI-555555?style=flat) ![Generative AI](https://img.shields.io/badge/Generative_AI-555555?style=flat) |  |

<sub>*Estudando / cursos*: formação complementar (cursos introdutórios), ainda sem uso em projeto publicado. *Generative AI*: uso como ferramenta de apoio ao desenvolvimento.</sub>

---

### Projetos em destaque

#### [QRU Adesivos — Plataforma B2B](https://github.com/RaphaelBenevides/qru-adesivos-case) · [qruadesivos.com.br](https://qruadesivos.com.br)
Plataforma de gestão comercial que centraliza cotações, clientes, estoque e propostas da empresa. Em produção, **reduziu em cerca de 20% o tempo de resposta aos clientes**, segundo o time comercial. Responsável pelo projeto completo, do levantamento de requisitos à publicação. Código-fonte privado; case público com telas e arquitetura.
- Catálogo de produtos com **visualização interativa em 3D** e pedido de cotação
- Painel administrativo: pipeline comercial, clientes, controle de estoque por lote e validade, propostas em PDF, perfis de acesso e relatórios
- API REST própria com autenticação JWT e banco **PostgreSQL** (Neon)
- Auditoria de segurança baseada no **OWASP Top 10**, com **57 testes automatizados de segurança**

`Next.js` `React` `TypeScript` `Node.js` `Express` `PostgreSQL` `Three.js` `Vitest` · publicado na Hostinger

#### [ZippyWall](https://github.com/RaphaelBenevides/zippywall) · [zippywall.com.br](https://zippywall.com.br)
Catálogo digital que apresenta os 42 produtos da marca e direciona a compra para o Mercado Livre. Em produção, **contribuiu para um aumento de cerca de 27% nas vendas**, segundo o time comercial. Responsável pelo planejamento, desenvolvimento e publicação.
- Catálogo com categorias, coleções, ambientes e busca
- Página de produto com galeria, zoom e direcionamento de compras ao **Mercado Livre**
- Favoritos salvos no navegador e SEO com metadata, Open Graph e JSON-LD
- Testes automatizados (Vitest), ESLint e CI no GitHub Actions

`Next.js` `React` `TypeScript` `Tailwind CSS` `Zustand` · publicado na Hostinger

#### [Aqua Alert](https://github.com/RaphaelBenevides/aqua-alert) · [demo](https://aqua-alert-vert.vercel.app) — Projeto Interdisciplinar FIAP (Global Solution)
Projeto Interdisciplinar da FIAP (Engenharia de Software), em equipe de 5 pessoas: sistema de monitoramento de enchentes que classifica o risco em Normal, Atenção ou Perigo, a partir do nível da água e da chuva. Responsável pela aplicação em TypeScript e React.
- **CRUD completo** consumindo uma API REST (MockAPI)
- Chuva e temperatura reais pela API Open-Meteo
- Arquitetura em camadas: services, utils, custom hooks e 13 componentes reutilizáveis
- Testes automatizados (Vitest) e CI no GitHub Actions

`React` `TypeScript` `Vite` `Tailwind CSS` `Axios` · deploy na Vercel

#### [NexusCam](https://motion-race-31276970.figma.site/) — Challenge FIAP com a Jovi
Protótipo de aplicativo que usa IA para organizar o material de estudo por matéria, criado em grupo no Challenge FIAP com a Jovi. **2º lugar e classificado para a segunda fase**. Responsável pelo design da experiência no Figma. A IA faz parte da proposta; o protótipo cobre a experiência do usuário, sem modelo implementado.

`Figma` `UX/UI` `Prototipagem` · protótipo navegável

---

### Formação

- **Engenharia de Software** — FIAP · em andamento (previsão de conclusão: dez/2029)
- **Tecnologia em Redes de Computadores** — UNIP · concluído em dez/2022
- Certificados de Cloud — Alura (nov/2026): [Começando em Cloud com **AWS**](https://cursos.alura.com.br/certificate/81bf52c6-d1ba-4432-8979-31dc0efadcb2) (8h) · [Computação em Nuvem com **Azure**](https://cursos.alura.com.br/certificate/bb89b59c-756d-428c-927a-b43f1466cabd) (20h) · [Google Cloud Storage](https://cursos.alura.com.br/certificate/2fddeabd-5038-4d35-8ff7-a2cc20874a17) (5h)
- Certificado [Git e GitHub: compartilhando e colaborando em projetos](https://cursos.alura.com.br/certificate/054713e6-91a3-4bca-b18a-be6aa365dec4) — Alura (jun/2026, 8h)
- Certificado **Capacitação em Inteligência Artificial** — Eureca, em parceria com o MIT e a CNEX (dez/2026, 2h)
- Certificado **Python Development (Nano Course)** — FIAP (mai/2026, 80h) · [validar](https://on.fiap.com.br/validar-certificado/) com a chave `09C1B416F43D83D84669DB7D7379E03F`

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat)](https://www.linkedin.com/in/raphael-benevides) [![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:raphael.benevides224@gmail.com)
