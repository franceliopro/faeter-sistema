# Faeter — primeiro fluxo real da nova Véxora

## Decisão
Recomeçar limpo na Cloudflare, usando a Véxora antiga apenas como referência. A Faeter pode ser um sistema próprio, com aplicativo, banco, arquivos e domínio separados; outras operações podem nascer depois como sistemas próprios, reaproveitando padrões comprovados sem compartilhar um núcleo multi-empresa prematuro. Nada entra porque existia antes; entra somente quando fizer parte de um fluxo real, publicado e testado.

## Primeira entrega
Um único fluxo completo da Faeter:

1. Administrador entra com login seguro.
2. Cadastra curso, turma e aluno.
3. Matricula o aluno na turma.
4. Define mensalidade e vencimento.
5. Gera a cobrança do mês.
6. Registra pagamento por link ou recebimento em espécie.
7. Consulta aluno, matrícula, cobranças e histórico sem mistura de dados.

## Base técnica
- Conta Cloudflare própria da Faeter, separada dos sites pessoais, sempre no plano gratuito.
- Cloudflare Workers: interface e API.
- Cloudflare D1: banco inicial.
- Cloudflare R2: arquivos, somente quando o fluxo precisar.
- Cloudflare Queues: tarefas assíncronas, somente quando houver tarefa real.
- Segredos fora do código e do chat.
- Backup/exportação e restauração testados antes de dados reais.

## Fora da primeira entrega
- Igrejas e sistema oficial.
- Fermata e Rastreabem.
- Chatbot, IA, Browser Agent, SearXNG, voz e automações amplas.
- Documentos complexos, exames, certificados, EJA e área do aluno/professor.
- Qualquer tela sem operação real por trás.

## Critério de pronto
A entrega só está pronta quando estiver publicada na Cloudflare e o fluxo inteiro for executado com um aluno de teste, incluindo erro, cobrança duplicada evitada, pagamento registrado e histórico conferido.
