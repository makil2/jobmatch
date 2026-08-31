# PRD — JobMatch

## 1. Visão geral

**Nome do produto:** JobMatch
**Tipo:** Aplicativo web
**Problema central:** Candidatos a vagas de emprego têm dificuldade em adaptar seus currículos para cada oportunidade específica, especialmente considerando que grande parte dos processos seletivos passa primeiro por sistemas automáticos de triagem (ATS), que descartam currículos mal formatados ou sem as palavras-chave certas.

## 2. Objetivo do produto

Permitir que o candidato cadastre seu currículo uma única vez e, para cada vaga de interesse, obtenha automaticamente:

- Uma análise objetiva de compatibilidade com a vaga.
- Uma versão do currículo reescrita e otimizada para passar por sistemas ATS, mantendo veracidade das informações.

## 3. Persona principal

**Candidato em busca ativa de emprego**, que:

- Se candidata a múltiplas vagas simultaneamente.
- Não tem tempo ou conhecimento técnico para adaptar manualmente o currículo a cada vaga.
- Já foi ou teme ser filtrado por sistemas ATS antes mesmo de um recrutador humano ver seu currículo.

## 4. Problema e hipótese

**Problema:** Currículos genéricos têm menor taxa de aprovação em triagens automáticas, e adaptar manualmente cada currículo é demorado e impreciso.

**Hipótese:** Se o candidato puder colar a vaga e receber automaticamente uma análise de match + um currículo reescrito com as palavras-chave certas, sua taxa de resposta positiva em processos seletivos aumenta.

## 5. Escopo do MVP

### Dentro do escopo
- Cadastro/edição de currículo mestre (formulário estruturado)
- Cadastro de vaga via texto colado
- Análise de match (score, skills correspondentes, skills faltantes, recomendações)
- Geração de currículo otimizado para ATS por vaga
- Exportação do currículo gerado
- Histórico de vagas e currículos gerados
- Acesso direto ao app, sem autenticação (sessão única)

### Fora do escopo (fases futuras)
- Autenticação e multiusuário
- Upload de currículo em PDF com parsing automático
- Importação de vaga por link/URL
- Comparação lado a lado entre versões de currículo
- Notificações ou acompanhamento de status de candidatura

## 6. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF01 | O sistema deve permitir cadastrar um currículo mestre estruturado (dados pessoais, resumo, experiências, formação, skills, idiomas, certificações) |
| RF02 | O sistema deve permitir editar o currículo mestre a qualquer momento |
| RF03 | O sistema deve permitir cadastrar uma vaga colando o texto da descrição |
| RF04 | O sistema deve calcular um score de compatibilidade entre currículo e vaga via IA |
| RF05 | O sistema deve exibir skills correspondentes e skills faltantes entre currículo e vaga |
| RF06 | O sistema deve gerar uma versão do currículo otimizada para a vaga, sem inventar informações não presentes no currículo mestre |
| RF07 | O currículo gerado deve seguir formatação ATS-friendly (sem tabelas, colunas, ícones ou gráficos) |
| RF08 | O sistema deve permitir exportar o currículo gerado |
| RF09 | O sistema deve manter um histórico de vagas analisadas e currículos gerados |

## 7. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF01 | Interface responsiva (mobile-first) |
| RNF02 | Uso de shadcn/ui como design system, com paleta azul claro, branco e amarelo claro |
| RNF03 | Chamadas à API de IA isoladas em Edge Functions separadas (matching e geração), para permitir ajuste independente de prompts |
| RNF04 | Tratamento de erros de API (timeout, resposta malformada) com feedback visual ao usuário |
| RNF05 | Modelo de dados preparado para futura adição de autenticação, sem necessidade de redesenho |

## 8. Fluxo principal do usuário

1. Usuário acessa o app e cadastra o currículo mestre.
2. Usuário cola a descrição de uma vaga.
3. Usuário solicita análise de compatibilidade e visualiza o resultado (score, skills, recomendações).
4. Usuário solicita geração do currículo otimizado para aquela vaga.
5. Usuário revisa, exporta e/ou salva o currículo gerado no histórico.

## 9. Métricas de sucesso (futuras)

- Tempo médio para gerar um currículo adaptado a uma vaga
- Taxa de uso repetido (número de vagas analisadas por usuário)
- Percepção de aumento na taxa de resposta em candidaturas (pesquisa qualitativa com usuários)

## 10. Stack técnica

- Frontend: React + shadcn/ui + Tailwind CSS
- Backend: Supabase (Postgres + Edge Functions)
- IA: API da Anthropic (Claude)
- Plataforma de build: Lovable
