# Roteiro de fala: A3 · Catraca Universitária Inteligente na AWS

Duração estimada: **15 a 18 minutos**, contando cerca de 4 minutos de demonstração. O tempo indicado em cada slide é aproximado. O texto é uma sugestão: não precisa decorar, basta usar como guia.

---

## Slide 1 · Capa (≈ 30 s)

> Boa noite. Eu sou o Andrey, e vou apresentar a nossa proposta para a A3 de Sistemas Distribuídos.
>
> O desafio pedia uma arquitetura escalável em nuvem, baseada em microsserviços na AWS. Nós aplicamos isso a um problema concreto: a **catraca de uma universidade**. Ela só libera a entrada se a matrícula estiver ativa e a mensalidade em dia, conta quem entra e quem sai e precisa aguentar o pico do início de cada turno.
>
> Embaixo do título estão os seis microsserviços que compõem o sistema. Vou explicar cada um deles daqui a pouco.

---

## Slide 2 · O problema (≈ 1 min)

> Primeiro, o problema. Hoje, cada campus tem um servidor local que controla as catracas. Esse servidor é um ponto único de falha: se ele cai, as catracas do campus param.
>
> A catraca também não conversa com o financeiro, então não sabe se o aluno pagou a mensalidade. Nos horários de pico, que são a entrada da manhã e a da noite, formam-se filas. E não existe nenhum dado consolidado de frequência ou de ocupação dos prédios.
>
> Do lado direito estão os objetivos do novo sistema. Ele precisa liberar a passagem só com matrícula ativa e mensalidade em dia, registrar cada entrada e saída, mostrar a ocupação de cada prédio em tempo real, avisar o aluno quando o acesso for negado e escalar sozinho no pico.
>
> O hardware da catraca e o ERP de cobrança da universidade ficam fora do escopo. Eles entram como sistemas externos que se integram por HTTP.

---

## Slide 3 · Requisitos (≈ 1 min)

> Esses objetivos viraram seis requisitos funcionais e seis não funcionais.
>
> Os funcionais são o que o sistema faz: validar a carteirinha, bloquear quem tem pendência, registrar as passagens, mostrar a ocupação, notificar o aluno e gerar relatórios.
>
> Os não funcionais são os que mais influenciam a arquitetura:
> - responder à catraca em **até 300 milissegundos**, o que nos levou a validar o acesso com uma única leitura no banco;
> - suportar **milhares de passagens por minuto**, o que pede filas e Auto Scaling;
> - operar em **duas Zonas de Disponibilidade**, para que a queda de uma zona não pare o sistema;
> - manter **cada serviço independente**, com o seu próprio banco;
> - criptografar os dados e respeitar a **LGPD**;
> - ter um **modo degradado**, para a catraca funcionar mesmo sem a nuvem.

---

## Slide 4 · Os seis microsserviços (≈ 1 min 15 s)

> A solução tem seis microsserviços, e cada um tem uma única responsabilidade.
>
> - O **Acesso**, em destaque, é o único que fica no caminho crítico. Ele recebe a leitura da catraca e decide se libera ou nega.
> - O **Cadastro** mantém os alunos, as carteirinhas e a situação da matrícula.
> - O **Financeiro** mantém as mensalidades e recebe do ERP as baixas de pagamento.
> - O **Registro de Passagens** grava o histórico de entradas e saídas e calcula a ocupação.
> - A **Notificação** avisa o aluno por e-mail e push quando o acesso é negado.
> - Os **Relatórios** fornecem o painel de ocupação e a frequência por período.
>
> Seguimos o padrão *database per service*: cada serviço tem o seu banco, e nenhum lê a tabela de outro. Cada um também roda no seu próprio grupo de instâncias EC2 com Auto Scaling. Assim, um serviço pode ser atualizado, escalado ou até cair sem derrubar os outros.

---

## Slide 5 · Diagrama da arquitetura (≈ 1 min 30 s)

> Aqui está o diagrama conceitual, que se lê da esquerda para a direita.
>
> À esquerda estão os sistemas externos: as **catracas**, que se conectam por HTTPS com certificado próprio, e o **ERP**, que avisa os pagamentos por um webhook.
>
> Todo o tráfego externo entra por um único ponto: o **Application Load Balancer**. Antes dele ficam o Route 53, que faz o DNS, e o AWS WAF, que filtra ataques. O ALB termina o TLS e roteia cada requisição pelo caminho: `/acessos` vai para o Acesso, `/alunos` vai para o Cadastro, e assim por diante.
>
> No centro, dentro da linha tracejada, está a **VPC**. Os seis serviços ficam em sub-redes privadas, sem IP público, distribuídos em duas zonas.
>
> À direita ficam os serviços gerenciados. O **SNS com o SQS** é o barramento de eventos entre os serviços. O **DynamoDB com o S3** guarda os dados, e os serviços acessam o banco por um VPC Endpoint, sem passar pela internet.
>
> Na faixa de baixo estão os serviços transversais, que valem para tudo: IAM, KMS, Secrets Manager, CloudWatch e CloudTrail.

---

## Slide 6 · Comunicação entre os serviços (≈ 1 min 30 s)

> Os serviços se comunicam pela rede de duas formas.
>
> A **síncrona**, por HTTP/REST, é usada quando alguém está esperando a resposta: a catraca esperando para girar, ou a secretaria esperando para confirmar uma alteração.
>
> A **assíncrona**, por eventos no SNS e no SQS, é usada quando o resultado pode vir depois. Quem publica um evento não sabe quem vai consumi-lo. Além disso, a fila guarda as mensagens enquanto o consumidor estiver fora do ar, então nada se perde.
>
> A decisão mais importante do projeto está no quadro laranja. O serviço de Acesso **não chama o Financeiro** a cada passagem. Se chamasse, a latência dos dois serviços se somaria, e a queda do Financeiro pararia todas as catracas.
>
> Em vez disso, o Acesso mantém uma cópia própria, a tabela **Elegibilidade**, atualizada pelos eventos que o Cadastro e o Financeiro publicam. Na hora da passagem, basta uma leitura.
>
> O preço dessa escolha é a **consistência eventual**: quando o aluno paga, pode levar alguns segundos para a catraca liberar. Para um controle de acesso, essa troca vale a pena.

---

## Slide 7 · O caminho de uma passagem (≈ 1 min 15 s)

> Este slide mostra o caminho completo de uma passagem.
>
> A linha de cima é o **caminho crítico**, ou seja, o que a catraca espera:
> 1. a catraca lê a carteirinha e envia a requisição;
> 2. o ALB valida o certificado e escolhe uma instância saudável;
> 3. o Acesso faz **uma única leitura** na tabela Elegibilidade;
> 4. o Acesso decide se a matrícula está ativa e a mensalidade em dia;
> 5. a catraca recebe a resposta: LIBERADO ou NEGADO.
>
> A linha de baixo acontece **depois, em segundo plano**:
> 6. o Acesso publica o evento da passagem no SNS;
> 7. o SNS copia esse evento para cada fila interessada;
> 8. o Registro grava a passagem e atualiza a ocupação do prédio;
> 9. se o acesso foi negado, a Notificação avisa o aluno.
>
> Ou seja, gravar o histórico e contar a ocupação nunca atrasa a catraca.

---

## Slide 8 · Por que DynamoDB (≈ 1 min)

> Para o banco, escolhemos o **Amazon DynamoDB**, que é NoSQL, distribuído e gerenciado.
>
> O motivo está no padrão de acesso do sistema. Cada passagem é uma gravação pequena, e a catraca sempre busca o aluno pela carteirinha, uma chave conhecida. Um banco relacional exigiria escalar a escrita verticalmente ou dividir os dados manualmente.
>
> No DynamoDB:
> - os dados se particionam sozinhos entre vários servidores;
> - no modo sob demanda, a capacidade acompanha o pico sem ajuste manual;
> - a leitura por chave leva milissegundos, em qualquer volume;
> - dá para adicionar atributos sem migração;
> - os dados ficam replicados em três zonas, com criptografia e backup;
> - o Streams e o TTL ajudam a reagir a mudanças e a expirar registros antigos.

---

## Slide 9 · Modelagem das tabelas (≈ 1 min)

> Cada serviço tem as suas tabelas, e cada tabela foi desenhada para a consulta que ela atende. No DynamoDB, a chave de partição define onde o dado fica guardado.
>
> - A **Elegibilidade** usa o `cartaoId` como chave, porque a catraca só conhece a carteirinha.
> - As **Passagens** usam o aluno e a data, o que permite ver o histórico de cada aluno. Os registros expiram depois de 13 meses.
> - A **Ocupacao** é um contador atômico por prédio.
> - **Alunos** e **Mensalidades** pertencem ao Cadastro e ao Financeiro.
>
> Há dois cuidados importantes. O contador de ocupação é dividido em **10 pedaços por prédio**, para que, no pico, as gravações não se concentrem num único ponto do banco. E as gravações são **idempotentes**: como uma fila pode entregar a mesma mensagem duas vezes, usamos o `eventoId` numa escrita condicional, para que a mesma passagem nunca seja contada em dobro.

---

## Slide 10 · Escalabilidade (≈ 1 min 15 s)

> Os picos deste sistema são previsíveis: as entradas se concentram nos 30 minutos antes de cada turno. Por isso, usamos dois tipos de política de Auto Scaling.
>
> A **agendada** aumenta o número mínimo de instâncias antes do pico. Por exemplo, o Acesso passa a ter no mínimo 8 instâncias às 6h30, 12h30 e 18h30.
>
> A **dinâmica** reage ao imprevisto. O Acesso escala pelo número de requisições por instância, o Registro e a Notificação pelo tamanho da fila, e os demais pela CPU.
>
> O mínimo de duas instâncias garante uma em cada zona. Esses números são pontos de partida, que seriam calibrados com um teste de carga.
>
> Embaixo estão os outros mecanismos:
> - o ALB tira do rodízio a instância que falha;
> - as filas absorvem o pico sem perder passagens;
> - o DynamoDB sob demanda acompanha o tráfego;
> - como os serviços não guardam estado, qualquer instância pode atender qualquer requisição.

---

## Slide 11 · Monitoramento (≈ 45 s)

> O monitoramento é feito pelo **Amazon CloudWatch**, com cinco alarmes:
> - a latência da catraca acima de 300 milissegundos escala o Acesso;
> - os erros 5xx avisam a equipe;
> - uma mensagem parada na fila há mais de um minuto escala o Registro;
> - qualquer mensagem na fila de mensagens mortas indica um erro a investigar;
> - qualquer requisição limitada no DynamoDB indica que as chaves precisam ser revistas.
>
> Os mesmos sinais que avisam a equipe também acionam o Auto Scaling. Os logs ficam no CloudWatch Logs, e um painel mostra as passagens por minuto e a ocupação.

---

## Slide 12 · Responsabilidade compartilhada (≈ 1 min)

> Para a segurança, partimos do **modelo de responsabilidade compartilhada** da AWS.
>
> A AWS cuida da segurança **da** nuvem: os data centers, o hardware, a rede global, as regiões e zonas, além do sistema operacional e das atualizações dos serviços gerenciados.
>
> A universidade cuida da segurança **na** nuvem, ou seja, de tudo o que ela configura: o sistema operacional e a aplicação nas instâncias EC2, os usuários e permissões no IAM, as regras de rede e a criptografia dos dados.
>
> A divisão muda conforme o serviço. No DynamoDB, a AWS faz quase tudo; no EC2, muito mais fica com a universidade. Mas os dados pessoais dos alunos são sempre responsabilidade da universidade, inclusive diante da LGPD.

---

## Slide 13 · Controles de segurança (≈ 1 min 15 s)

> Os três pontos pedidos no enunciado são estes.
>
> **Controle de acesso.** Cada serviço tem o seu próprio perfil no IAM, sem nenhuma senha ou chave escrita no código. Seguimos o menor privilégio: o serviço de Acesso, por exemplo, não tem permissão nenhuma na tabela de Mensalidades. As pessoas entram com MFA, os segredos ficam no Secrets Manager e cada catraca tem o seu próprio certificado. Se uma catraca for roubada, basta revogar o certificado dela.
>
> **Proteção da rede.** Na sub-rede pública ficam só o load balancer e o NAT. Os serviços ficam em sub-redes privadas, e os security groups formam uma cadeia: de fora, só se chega ao ALB, e só o ALB fala com as instâncias. Completam a proteção o WAF, as Network ACLs e os VPC Endpoints.
>
> **Criptografia.** Em trânsito, usamos HTTPS com TLS 1.2 ou superior. Em repouso, o DynamoDB, as filas, o S3 e os discos são criptografados com chaves do KMS. E o CloudTrail registra todas as ações feitas na conta.

---

## Slide 14 · Confiabilidade (≈ 1 min)

> Do lado da confiabilidade, o objetivo é que a catraca continue funcionando mesmo quando uma peça cai.
>
> - Tudo opera em **mais de uma zona**.
> - Uma mensagem que falha três vezes vai para a **fila de mensagens mortas**, sem travar as outras.
> - A **idempotência** permite reprocessar mensagens sem duplicar dados.
> - Há **backups** com recuperação pontual.
>
> O destaque é o **modo degradado**. Se a conexão com a nuvem cair, a catraca valida o aluno pela última lista sincronizada e guarda as passagens. Quando a conexão volta, ela envia tudo, e o `eventoId` evita registros duplicados.
>
> Quanto à LGPD, a catraca nunca recebe valores financeiros, só "liberado" ou "negado", e o histórico tem prazo de retenção definido.

---

## Slide 15 · Demonstração (≈ 4 min)

**Antes da apresentação:** deixe o painel aberto. No terminal, dentro da pasta `catraca-sd`, rode `source .venv/bin/activate` e depois `python iniciar.py`. O painel abre em http://127.0.0.1:8000. Se quiser, coloque a velocidade da animação em torno de 900 ms.

> Para mostrar a arquitetura funcionando, construímos uma simulação local. Cada microsserviço roda como um processo Python separado, na sua própria porta, e eles conversam pela rede como na AWS. O painel anima o caminho de cada requisição.

Mude para o painel e siga o roteiro:

1. **Caminho feliz.** Escolha Ana Souza e clique em *Passar cartão*.
   > Vejam a requisição indo do navegador ao ALB e ao Acesso, uma leitura no banco e a resposta voltando. A faixa verde na linha do tempo marca o momento em que a catraca recebeu a resposta. O que aparece depois disso acontece pelas filas.
2. **Pendência financeira.** Escolha Bruno Lima e passe o cartão.
   > Ele foi barrado por mensalidade atrasada, e a Notificação já avisou o aluno.
3. **Consistência eventual.** Na Secretaria, clique em *Pagar* na mensalidade atrasada do Bruno e passe o cartão de novo.
   > O Financeiro publicou um evento, o Acesso atualizou a cópia dele, e agora o Bruno entra.
4. **Balanceamento e falha.** Em *Simular falhas*, derrube o `acesso-A` e passe alguns cartões.
   > O ALB percebeu a falha e mandou tudo para o Acesso B. A catraca nem notou.
5. **Fila como amortecedor.** Derrube o `registro` e passe três ou quatro cartões. Mostre o contador da `fila-registro` subindo e depois religue o serviço.
   > Todo mundo continuou entrando. As passagens ficaram guardadas na fila e, quando o Registro voltou, foram processadas, e a ocupação foi atualizada.

Antes de voltar aos slides, religue tudo o que foi derrubado.

---

## Slide 16 · Conclusão (≈ 45 s)

> Para concluir, a proposta atende aos quatro eixos do desafio:
> - **microsserviços** em EC2 atrás de um ALB, integrados por HTTP e por eventos;
> - **NoSQL** com o DynamoDB, modelado para escrita intensa e leitura por chave;
> - **escalabilidade** com Auto Scaling agendado e dinâmico, filas e CloudWatch;
> - **segurança** com menor privilégio, rede privada e criptografia de ponta a ponta.
>
> A decisão central foi trocar a consistência imediata por disponibilidade e baixa latência, o que faz sentido num controle de acesso. Como próximos passos, faríamos um teste de carga para calibrar o Auto Scaling e avaliaríamos a migração para contêineres, com o ECS, se o número de serviços crescer.
>
> Obrigado. Fico à disposição para perguntas.

---

## Perguntas prováveis

**"E se o barramento (SNS/SQS) cair?"**
Na AWS, o SNS e o SQS são gerenciados e replicados em várias zonas, então isso é raro. Mesmo assim, a catraca continua respondendo, porque o caminho crítico não depende das filas. Para não perder o evento, o serviço poderia tentar publicar de novo ou usar o padrão *outbox*, que grava o evento junto com o dado e publica depois. A demonstração mostra esse caso como "evento perdido".

**"Por que não chamar o Financeiro direto? Seria mais simples."**
Seria mais simples, mas somaria a latência dos dois serviços e criaria um acoplamento: se o Financeiro caísse, todas as catracas parariam. Com a visão materializada, o Acesso continua funcionando com a última situação conhecida de cada aluno.

**"Quanto tempo leva para um pagamento liberar a catraca?"**
O tempo de o evento atravessar a fila, normalmente alguns segundos. Isso é a consistência eventual, uma escolha consciente do projeto.

**"Por que EC2 e não Lambda ou contêineres?"**
O enunciado pedia instâncias de computação virtual e balanceadores de carga, e o EC2 com Auto Scaling atende a isso. Contêineres com o ECS seriam o passo natural quando o número de serviços crescer.

**"Como vocês garantem que a mesma passagem não é contada duas vezes?"**
Cada evento tem um `eventoId` único, e a gravação no DynamoDB é condicional: ela só acontece se o registro ainda não existir. Se a fila entregar a mesma mensagem de novo, a segunda gravação é recusada.
