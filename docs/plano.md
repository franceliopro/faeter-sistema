# Faeter — plano do sistema próprio

## Princípios
- Sistema independente da Faeter, em conta Cloudflare própria e plano gratuito.
- Mobile First, instalável como PWA, com notificações push reais e preferências por tipo de aviso.
- Uma atendente central concentra secretaria, financeiro e atendimento; outros atendentes podem assumir conversas sem perder histórico.
- Professores gerenciam aulas, presença, materiais, slides, provas e notas.
- Alunos veem somente disciplinas liberadas/pagas, na sequência do curso.
- IA usa as mesmas ações e permissões do sistema, com auditoria; ações sensíveis exigem aprovação humana.
- Nenhuma função é considerada pronta sem estar publicada e testada no fluxo real.

## Atendimento omnichannel
Canais desejados: WhatsApp, Instagram, Facebook/Messenger e TikTok, incluindo mensagens, comentários e reações quando a plataforma permitir.

Decisão inicial: usar Zernio como camada única de canais, porque ele já unifica esses canais e webhooks. Manter uma camada interna de canais para trocar depois por Meta oficial sem reconstruir a caixa de entrada.

Caixa de entrada:
- conversa única por pessoa/canal, com vínculo opcional ao aluno ou lead;
- fila central, responsáveis, transferência, etiquetas, prioridade e status;
- respostas rápidas e textos pré-prontos com variáveis;
- histórico, anexos, notas internas e registro de quem respondeu;
- janela de resposta de cada plataforma visível para o atendente;
- IA pode sugerir ou responder conforme regra, sempre podendo transferir para humano.

## Pessoas e acessos
- Gestão: configuração total, relatórios e permissões.
- Secretaria/financeiro central: alunos, matrículas, cobranças, documentos e atendimento.
- Atendentes: conversas atribuídas e ações autorizadas.
- Professores: disciplinas, turmas, aulas, presença, materiais, slides, provas e notas.
- Alunos: disciplinas liberadas, aulas gravadas, apostilas, provas, notas, presença e financeiro.
- Leads de cursos avulsos: contato e histórico de participação, sem acesso acadêmico completo até virarem alunos.

## Bacharel Livre em Teologia
- Cerca de 33 disciplinas, em sequência, ao longo de aproximadamente 2 anos e meio.
- Cada mensalidade corresponde a uma disciplina sequencial.
- O aluno só vê disciplinas pagas/liberadas.
- Cada disciplina tem Aula 1, Aula 2, Aula 3, Aula 4 e Prova.
- A prova é liberada automaticamente na última segunda-feira do mês, respeitando pagamento e liberação da gestão/professor quando aplicável.
- Prova sempre com 5 perguntas de múltipla escolha, uma resposta correta, valendo 2 pontos cada, total 10.
- Registro de presença em aula e prova, notas e histórico completo.
- Aulas presenciais têm versão gravada online para quem faltar, liberada conforme regra da disciplina.

## Apostilas e slides HTML
- Cada disciplina possui apostila HTML interativa e slide HTML rico, com CSS/JS controlado pelo sistema.
- Leitura no celular e computador: zoom, página anterior/próxima, índice e progresso.
- Anotações privadas por usuário, aluno ou professor, vinculadas à página/trecho.
- Professor acessa todas as disciplinas e slides, mas não altera o original.
- Professor pode duplicar, adaptar, ampliar e usar sua própria versão.
- Slide pode ter links e vídeos do YouTube por página, abertos em modal na tela de apresentação.
- Conteúdo do professor e conteúdo exibido ao aluno/datashow podem ser diferentes.

## Datashow e controle pelo celular
- PC conectado ao datashow abre a apresentação e mostra QR Code.
- Professor autentica/pareia o celular por QR Code.
- Celular vira controle remoto: avançar/voltar, abrir links/vídeos e acionar interações.
- Tela do datashow mostra somente a versão do aluno; anotações e controles ficam no celular do professor.

## Matrícula, documentos e assinatura
- Ficha de matrícula digital no modelo da Faeter.
- Assinatura digital simples com trilha de auditoria, como a experiência criada na Véxora.
- Criador de documentos por templates, variáveis e cabeçalho da Faeter.
- Documentos gerados ficam ligados ao aluno/lead e podem ser enviados pelos canais autorizados.

## Cursos avulsos e leads
- Cursos de 1, 2, 3 dias ou uma semana, como Grego, Hebraico, Batalha Espiritual e Homilética.
- Gestão de inscritos, presença, pagamento e certificado quando houver.
- Participante vira lead para próximos cursos e nutrição para o Bacharel.
- Histórico por curso, interesse, origem e conversas; conversão para aluno preserva o histórico e encerra a nutrição de prospecto.

## Automações configuráveis
- Gatilho, condição, canal, modelo de mensagem, atraso e responsável.
- Lembrete de aula.
- Mensagem por falta, por exemplo 3 horas depois do fim da aula.
- Cobrança, vencimento, pagamento confirmado e disciplina liberada.
- Prova liberada, nota publicada e curso avulso próximo.
- Respeitar consentimento, opt-out, horário e janela de resposta de cada canal.

## Agente e assistente com computador
- Assistente interno conversa com gestão, secretaria, atendentes e professores e executa ações por ferramentas internas do sistema.
- Agente com navegador/computador isolado pode pesquisar, abrir páginas, preparar cadastros, alterar conteúdos e executar tarefas externas autorizadas.
- O agente interage com as redes pelos canais conectados, responde perguntas e comentários conforme regras, e transfere para humano quando necessário.
- A IA conhece alunos, turmas, disciplinas, financeiro, conversas, documentos e automações por ferramentas internas.
- Pode consultar, preparar respostas, cadastrar, liberar, cobrar e gerar documentos dentro da permissão concedida.
- Toda ação fica registrada com evidência; exclusões, cobranças, liberações, publicações e envios em massa podem exigir aprovação.
- A IA não recebe acesso maior que o usuário que a acionou e suas credenciais ficam fora do chat e do código.

## Base técnica gratuita
- Cloudflare Workers: PWA e API.
- Cloudflare D1: dados principais.
- Durable Objects: presença em tempo real, caixa de entrada e controle do datashow.
- R2: arquivos e HTML versionado quando necessário, dentro da faixa gratuita.
- Queues/Cron: automações e envios programados.
- Web Push: notificações do PWA; no iPhone, o app precisa estar adicionado à Tela de Início.
- Zernio: canais sociais inicialmente.
- InfinitePay: links de mensalidade e confirmação de pagamento.

## Ordem de construção
1. Fundação: login, papéis, PWA, alunos, cursos, turmas, matrícula e financeiro básico.
2. Disciplina sequencial: pagamento libera disciplina, aulas, apostila e prova de 5 questões.
3. Professor: presença, notas, materiais, duplicação de slides e datashow por QR Code.
4. Atendimento: Zernio, caixa central, multiatendentes, respostas rápidas e push.
5. Documentos: ficha, assinatura e templates.
6. Cursos avulsos, leads, automações e IA operadora.
7. Endurecimento: backup/restauração, auditoria, relatórios e operação com aluno real piloto.

## Decisões ainda necessárias
- Horário de abertura/fechamento da prova na última segunda-feira, tentativas e recuperação.
- Regra exata entre pagamento, liberação do professor e liberação da gestão.
- Presença online: assistir à gravação conta presença ou apenas repõe conteúdo?
- Prazo de acesso à disciplina após pagamento e tratamento de inadimplência.
- Quais notificações são realmente importantes para cada papel.
