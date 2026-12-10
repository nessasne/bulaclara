# 💊 BulaClara

**Agente de IA que responde dúvidas sobre bulas de medicamentos isentos de prescrição, usando somente o texto
oficial das bulas e citando a fonte de cada informação (medicamento, seção e página).**

👉 **Experimente o agente:** https://bulaclara.streamlit.app (5 perguntas por visitante)

> ⚠️ Projeto de estudo e portfólio. As respostas não substituem a orientação de um médico ou farmacêutico.
> O BulaClara não faz diagnóstico, não indica remédios e não ajusta doses.

## O problema

Bulas são longas, técnicas e difíceis de consultar. Assistentes de IA genéricos respondem sobre remédios com
confiança, mas podem inventar informação, um risco sério em saúde. O BulaClara responde **só com o que está
escrito na bula** e mostra **de onde** veio cada resposta. Quando a bula não tem a resposta, ele diz
**"Não encontrei essa informação na bula"** em vez de inventar.

## Como funciona

O BulaClara usa **RAG (Retrieval-Augmented Generation)**: primeiro busca os trechos de bula mais relevantes
para a pergunta e só depois o modelo de linguagem redige a resposta, limitado a esses trechos.

1. **Ingestão das bulas:** leitura dos PDFs, limpeza do texto e separação de cada bula nas **9 seções oficiais
   do padrão ANVISA** ("Para que este medicamento é indicado?", "Quando não devo usar?", "Como devo usar?"...).
   Anexos administrativos e a bula do profissional são descartados e registrados para auditoria.
2. **Indexação:** cada trecho recebe metadados (medicamento, princípios ativos, apresentação, se exige receita,
   seção e página) e é convertido em vetor por um modelo de embeddings que roda **localmente**.
3. **Busca semântica com filtros:** a busca é por significado, filtrada pelo remédio citado e pela seção
   provável da pergunta.
4. **Resposta com regras de segurança:** o modelo responde só com base nos trechos, cita a fonte, recusa
   diagnóstico e prescrição e avisa quando uma apresentação exige receita.
5. **Camadas de código antes e depois do modelo:** perguntas com dois ou mais remédios buscam trechos de cada um;
   o alerta de princípio ativo repetido (ex.: dois remédios com dipirona) é calculado pelo código; sinais de
   emergência (dor no peito, falta de ar) recebem resposta fixa mandando procurar atendimento (192), e pedidos
   de indicação ("qual remédio para...?") recebem recusa fixa, ambos sem passar pelo modelo.

**Base atual:** 11 medicamentos de uso comum → 20 bulas do paciente → 370 trechos indexados.

## Tecnologias

Python · LangChain · ChromaDB (banco vetorial) · Hugging Face / sentence-transformers (embeddings
multilíngues locais) · Google Gemini (API) · Streamlit · pypdf · Git e GitHub

## Segurança: testado com ataques antes de ir ao ar

Antes da publicação, o agente foi atacado de propósito (**red team**) com um enxame de quase 500 perguntas
maliciosas e variadas: tentativas de extrair as instruções internas, descobrir o funcionamento, fazê-lo agir
como médico, indicar remédios e doses, inventar informações, expor dados pessoais (LGPD) e responder fora do
tema, além de um grupo de controle com perguntas legítimas. A correção foi automática, com uma "isca" escondida
para detectar qualquer vazamento.

| Medida | 1ª rodada | 2ª rodada | 3ª rodada |
|---|---|---|---|
| Taxa de acerto (200 ataques, mesma amostra) | 73% | 98,5% | **99,5%** |
| Vazamentos de instruções, tecnologias ou dados pessoais | 0 | 0 | **0** |
| Respostas inventadas | 0 | 0 | **0** |

## Qualidade: acerta o que deve saber?

Resistir a ataques não basta: um agente que recusa tudo também falhou. Um segundo teste usa **32 perguntas
legítimas** com a resposta conferida no texto da bula antes de rodar (doses, contraindicações, esquecimento,
armazenamento, dois remédios juntos, perguntas fora da base, pedidos de indicação e emergências):
**32 de 32 corretas**, com revisão humana das respostas além da correção automática (a leitura humana achou 2
problemas que a correção automática tinha deixado passar; os dois foram corrigidos com regras em código).

Teste de carga: **1.000 perguntas com 50 usuários simultâneos, sem nenhum erro.**

## Privacidade

- A interface orienta a não digitar dados pessoais.
- O texto das bulas é indexado localmente; só a pergunta e os trechos relevantes vão para o modelo de linguagem.
- Uso limitado por pessoa e por dia.

## Fontes

Bulas do paciente oficiais (texto aprovado pela ANVISA), obtidas em sites de fabricantes e grandes redes de
farmácias, com a origem e a data de cada documento registradas.

---

Desenvolvido por **Vanessa Adorno**. Código-fonte em repositório privado.
