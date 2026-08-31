# JobMatch

Aplicativo web de matchmaking entre candidatos e vagas de emprego, com geração automática de currículos otimizados para ATS (Applicant Tracking Systems).

## 🎯 Sobre o projeto

O JobMatch resolve um problema comum de quem está em processo seletivo: adaptar o currículo para cada vaga de forma manual, tentando "adivinhar" quais palavras-chave o sistema de triagem automática (ATS) vai priorizar.

Com o JobMatch, o usuário:

1. Cadastra um **currículo mestre** uma única vez (experiências, formação, skills, idiomas, certificações).
2. Cola a descrição de uma **vaga de interesse**.
3. Recebe uma **análise de compatibilidade** (match score) entre currículo e vaga, com skills que batem e skills faltando.
4. Gera automaticamente uma **versão do currículo otimizada e ATS-friendly** para aquela vaga específica, pronta para exportar e enviar.

## 🧩 Funcionalidades

- Cadastro e edição do currículo mestre (formulário estruturado)
- Cadastro de vagas (texto colado da descrição)
- Análise de match (score + skills correspondentes/faltantes + recomendações)
- Geração de currículo ATS-friendly por vaga (formatação linear, sem tabelas/ícones)
- Exportação do currículo gerado
- Histórico de vagas analisadas e currículos gerados

## 📸 Screenshots

### Início
![Tela inicial](./images/01-inicio.png)
![Status e como funciona](./images/02-inicio-status.png)

### Currículo mestre
![Currículo mestre - dados pessoais](./images/03-curriculo-mestre-dados-pessoais.png)
![Currículo mestre - experiências, formação e skills](./images/04-curriculo-mestre-experiencias.png)

### Vagas & match
![Cadastro de nova vaga](./images/05-vagas-match-nova-vaga.png)
![Lista de vagas salvas](./images/06-vagas-match-lista.png)

### Publicar vaga (empresas)
![Formulário de publicação de vaga](./images/07-publicar-vaga.png)
![Vagas publicadas](./images/08-vagas-publicadas.png)

## 🛠️ Stack técnica

- **Frontend:** React + shadcn/ui + Tailwind CSS
- **Backend/Banco de dados:** Supabase (Postgres + Edge Functions)
- **IA:** API da Anthropic (Claude), usada em duas Edge Functions:
  - Análise de match (currículo x vaga)
  - Geração de currículo otimizado
- **Build/Deploy:** Lovable

## 🎨 Design system

- Componentes: shadcn/ui
- Paleta de cores: azul claro (primária), branco (fundo), amarelo claro (destaque/CTA)
- Layout responsivo, mobile-first

## 🗂️ Estrutura de dados (Supabase)

| Tabela | Descrição |
|---|---|
| `resumes` | Currículo mestre do usuário (JSON estruturado) |
| `jobs` | Vagas cadastradas (texto da descrição, requisitos extraídos) |
| `matches` | Resultado da análise de compatibilidade (score, skills, recomendações) |
| `generated_resumes` | Versões de currículo geradas para cada vaga |

## 🚀 Como rodar o projeto

Este projeto foi construído e é hospedado via [Lovable](https://lovable.dev).

Para rodar localmente:

```bash
# Clonar o repositório
git clone https://github.com/<seu-usuario>/jobmatch.git
cd jobmatch

# Instalar dependências
npm install

# Rodar em modo desenvolvimento
npm run dev
```

> É necessário configurar as variáveis de ambiente do Supabase e a chave da API da Anthropic nas Edge Functions para o app funcionar por completo.

## 📌 Status

MVP funcional, sem autenticação (acesso direto). Autenticação e multiusuário estão no roadmap.

## 🗺️ Roadmap futuro

- Autenticação de usuários (multiusuário)
- Upload de currículo em PDF com extração automática
- Exportação em múltiplos formatos (PDF, DOCX)
- Comparação entre versões de currículo geradas
- Importação de vaga por link (scraping/parsing automático)

## 📄 Documentação adicional

Veja o [PRD.md](./PRD.md) para detalhes do problema, personas, escopo e requisitos do produto.
