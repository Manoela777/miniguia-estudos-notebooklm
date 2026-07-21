# Miniguia de Estudos com NotebookLM: Como Funcionam os Bancos

Este repositório contém o projeto desenvolvido para o desafio de projeto da **DIO Bootcamp Bradesco - GenAI, Dados & Cyber**, com o objetivo de criar um caderno temático de estudos utilizando o **NotebookLM** como ferramenta de aprendizagem ativa. 

Aqui está documentada toda a curadoria de fontes, engenharia de prompts, lições aprendidas e o miniguia final consolidado.

---

## 🎯 Contexto e Objetivos

O assunto escolhido para este caderno temático é Como Funcionam os Bancos: Do Sistema Financeiro à Tecnologia Bancária. O foco é desmistificar o ecossistema bancário, entendendo desde a sua estrutura regulatória tradicional até as inovações tecnológicas que impactam o nosso dia a dia (como Pix e Open Finance).

### Objetivos de Estudo:
1. Compreender a estrutura do Sistema Financeiro Nacional (SFN), diferenciando o papel de quem dita as regras (Banco Central) de quem opera os serviços (Bancos).
2. Entender o modelo de negócios bancário tradicional (como o spread em contas, empréstimos e financiamentos).
3. Analisar a evolução dos meios de pagamento e os mecanismos de segurança e prevenção a fraudes na era digital.

> 💡 **Nota sobre o projeto:** O caderno de estudos deste projeto foi desenvolvido no **NotebookLM**. Você pode tentar acessar o link da área de trabalho [clicando aqui](https://notebooklm.google.com/notebook/6538a89a-cd7a-4d2f-b518-a8200c836ae9). Todo o conteúdo, fontes e respostas geradas pela IA foram documentados na íntegra neste README.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM e estruturar o "Guia Inteligente de Como Funcionam os Bancos", as fontes foram divididas em quatro pilares estratégicos:

### 1. Regulação e Estrutura do Sistema Financeiro
* **Estrutura do SFN:** Vídeo explicativo *"Sistema Financeiro Nacional: Entenda o que é e como funciona!"* (Canal Nath Finanças).
* **Regulação e Cidadania:** Portal de Cidadania Financeira e dados oficiais do [Banco Central do Brasil](https://www.bcb.gov.br/cidadaniafinanceira).
* **Indicadores do Setor:** Relatório de Economia Bancária do BCB ([PDF Oficial](https://www.bcb.gov.br/content/publicacoes/boxe_relatorio_de_economia_bancaria/reb2022b7p.pdf)).
* **Proteção ao Consumidor:** Portal [Gov.br Investidor](https://www.gov.br/investidor/pt-br).

### 2. Operações Bancárias Tradicionais (Crédito, Contas e Custódia)
* **Contas Bancárias:** Guia prático *"O que é e como funciona uma conta bancária"* (Blog Serasa).
* **Tipos de Crédito:** Manual *"Conheça os tipos de empréstimos disponíveis para consumidores"* (Banco Central).
* **Crédito de Longo Prazo:** Guia sobre Financiamentos e suas modalidades (Blog Serasa).

### 3. Evolução Tecnológica, Meios de Pagamento e Segurança
* **Evolução Histórica:** Vídeo educacional *"Evolução nas formas de pagamento"* (Khan Academy Brasil).
* **Pagamentos Instantâneos:** Central de Perguntas Frequentes (FAQ) sobre o Pix ([Banco Central](https://www.bcb.gov.br/meubc/faqs/s/pix)).
* **Inovação Aberta:** Portal Oficial do [Open Finance no Brasil](https://www.bcb.gov.br/estabilidadefinanceira/openfinance).
* **Segurança e Prevenção:** Guias de proteção contra fraudes da [UFRJ (Principais Golpes do Pix)](https://seguranca.tic.ufrj.br/noticias/pix-6-golpes/).

### 4. Distribuição de Investimentos
* **Mercado de Capitais:** Conteúdos educacionais para iniciantes na [Plataforma B3 Educação](https://edu.b3.com.br/).
* **Títulos Públicos:** Portal Oficial do [Tesouro Direto](https://www.tesourodireto.com.br/).

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante o uso do NotebookLM, foram testadas diferentes abordagens de perguntas para extrair informações precisas sobre regulação bancária e segurança cibernética, garantindo que a IA utilizasse apenas as fontes fornecidas.

### 🔄 Teste de Variações de Prompts e Respostas Obtidas

### 🔄 Teste de Variações de Prompts e Respostas Obtidas

#### 🔹 Tentativa 1 (Prompt Direto e Geral - Excelente para Visão Ampla)
* **Prompt:** `Como funciona a segurança do Pix contra golpes?`
* **Resultado Obtido:** A IA trouxe uma resposta muito completa e didática, dividida entre os mecanismos estruturais do sistema e as ações de prevenção do usuário.
* **Pontos Fortes:** Detalhou perfeitamente as regras de contenção do Banco Central — como o funcionamento do **MED** (bloqueio imediato e análise em até 7 dias), o **Bloqueio Cautelar** de até 72h, as **Notificações de Infração** para chaves suspeitas e as regras de limites noturnos. Também trouxe ótimos conselhos práticos de segurança humana (confirmar dados na tela, desconfiar de links e urgências).

#### 🔹 Tentativa 2 (Prompt Avançado com Persona e Restrição - Foco Técnico)
* **Prompt:** `Atuando como um especialista em Segurança da Informação Bancária, analise os guias do SPC Brasil e da UFRJ que foram fornecidos. Quais são as principais táticas usadas em golpes do Pix e quais as barreiras de segurança nativas do Banco Central (como o Mecanismo Especial de Devolução - MED) mencionadas nas fontes? Organize em tópicos.`
* **Resultado Obtido:** O modelo adotou uma postura mais técnica e focada na análise de riscos. Ele se aprofundou nas táticas de Engenharia Social (clonagem, falsas centrais, "Bug do Pix" e adulteração de QR Code em lives) e acrescentou detalhes operacionais avançados do ecossistema, como o uso de georreferenciamento para o bloqueio de limites.

### 🛠️ Dificuldades Encontradas & Soluções (Troubleshooting / "Cicatrizes")

* **Filtro de Fontes Inexistentes (A IA me corrigiu!):** No planejamento inicial do repositório, havia sido listado um suposto documento do "SPC Brasil". Ao rodar o prompt refinado exigindo análise estrita das fontes, a IA agiu com maturidade técnica e gerou um aviso de segurança (*disclaimer*):
  > *"Cabe ressaltar que os documentos disponibilizados incluem o guia de segurança da UFRJ, além de cartilhas oficiais do Banco Central do Brasil e do Serasa (não havendo materiais específicos do SPC Brasil nestas fontes)."*
* **Lição Aprendida/Solução:** Esse comportamento do NotebookLM provou a eficácia do uso de IAs baseadas em RAG (Geração Aumentada de Recuperação), que reduzem alucinações. O link do SPC Brasil foi removido da lista de fontes do repositório para garantir 100% de coerência e fidelidade entre a documentação do GitHub e o caderno de IA.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados

#### 1. A Estrutura do Sistema Financeiro Nacional (SFN)
* **Quem manda vs. Quem opera:** O SFN é dividido em órgãos normativos/supervisores (como o Banco Central) que garantem a segurança do mercado, e os agentes operacionais (como os bancos comerciais). Os bancos atuam principalmente na intermediação financeira: captam dinheiro de quem tem e emprestam para quem precisa (cobrando juros por esse risco).
* **Evolução Digital:** O dinheiro evoluiu do escambo para o papel-moeda e, hoje, funciona de forma massivamente digital. Ferramentas como o Pix transformaram o fluxo de caixa do ecossistema ao zerar tarifas bancárias para pessoas físicas em transações instantâneas de alta liquidez.

#### 2. Open Finance e a Nova Era Bancária
* **Compartilhamento de Dados:** O Open Finance permite que o cliente seja o verdadeiro dono dos seus dados financeiros. Por meio de APIs seguras e autorizadas, o usuário pode compartilhar seu histórico bancário com outras instituições para conseguir taxas de crédito e financiamentos muito mais baratas e personalizadas.

---

### 🗂️ Glossário de Conceitos Chave

* **Sistema Financeiro Nacional (SFN):** O conjunto de instituições, regras e instrumentos que viabilizam a circulação de dinheiro e o crédito na economia do país.
* **Intermediação Financeira:** O papel central dos bancos em conectar os agentes superavitários (poupadores/investidores) aos agentes deficitários (quem precisa de empréstimos).
* **Open Finance:** Sistema de ecossistema aberto onde dados financeiros podem ser compartilhados de forma segura entre diferentes bancos, desde que autorizado pelo cliente.
* **Mecanismo Especial de Devolução (MED):** Regra criada pelo Banco Central exclusiva para o Pix, desenhada para viabilizar a devolução de fundos em casos de fraudes ou golpes confirmados.

---

## ⚡ Prompts Reutilizáveis para Revisão Futura

Copie e cole estes prompts no seu NotebookLM sempre que precisar revisar ou aprofundar os estudos:

1. > *"Atue como um professor de introdução à economia. Com base no vídeo sobre o Sistema Financeiro Nacional, monte um resumo que diferencie o papel do Banco Central (BCB) do papel das instituições operacionais como os bancos comerciais."*
2. > *"Crie um estudo de caso prático onde um cliente deseja financiar um imóvel. Utilizando os textos da Serasa e do Banco Central sobre crédito, explique quais são os riscos envolvidos e como o Open Finance poderia ajudá-lo a conseguir uma taxa menor."*
3. > *"Gere um questionário de 3 perguntas com foco em segurança cibernética, abordando como se proteger dos principais golpes do Pix descritos nos manuais da UFRJ e do SPC Brasil. Coloque as respostas comentadas no final."*

---
Layout desenvolvido para o desafio de projeto da DIO. 🚀
