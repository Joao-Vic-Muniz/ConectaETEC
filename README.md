# ConectaETEC

Plataforma de apoio e comunidade para os alunos da ETEC de Peruíbe — para aproximar alunos, projetos e oportunidades dentro da escola.

## O que é

O ConectaETEC reúne em um só lugar o que hoje fica espalhado: informações sobre cursos, uma área para explorar a comunidade e um assistente virtual de apoio escolar e emocional.

## Funcionalidades

- **Home:** apresentação da plataforma e acesso rápido às seções.
- **Explorar:** descubra projetos e pessoas da comunidade.
- **Comunidade:** área de interação entre alunos, com chat de apoio.
- **Cursos da ETEC:** página com os cursos oferecidos.
- **Autenticação:** login e cadastro (sessão guardada localmente).
- **ChatAI — assistente virtual:** chat de apoio emocional e escolar, feito para conversar sobre dúvidas da escola, dificuldades nos estudos e encorajamento. Quando identifica que a pessoa precisa de ajuda profissional, sugere procurar um psicólogo — sem dar diagnósticos.

O assistente roda localmente com Ollama, sem depender de API paga.

## Stack

- React 19 + TypeScript + Vite
- React Router 7
- Tailwind CSS 4
- lucide-react (ícones)
- Ollama + Llama 3.2 (assistente virtual, local)

## Como rodar

### 1. Assistente virtual (Ollama)

Instale o Ollama e baixe o modelo:

```bash
ollama pull llama3.2
ollama serve
```

O Ollama precisa estar rodando em `http://localhost:11434`.

Detalhes completos em `OLLAMA_SETUP.md`.

### 2. Projeto

```bash
npm install
npm run dev
```

Abra `http://localhost:5173`.

Na página Comunidade, clique em “Quer conversar?” para abrir o chat com a IA.

## Estrutura

```
src/
├── pages/       # Home, Explore, Comunity, Auth, CursosEtecPage
├── components/  # Navbar, ChatAI
└── assets/      # imagens e logo
```

## Próximos passos

- [ ] Persistir usuários e posts em backend/banco de dados
- [ ] Melhorar a autenticação (hoje a sessão é local)
- [ ] Publicar uma versão de demonstração

## Autor

João Victor Muniz — estudante do 3º ano do curso técnico em ADS na ETEC de Peruíbe.
