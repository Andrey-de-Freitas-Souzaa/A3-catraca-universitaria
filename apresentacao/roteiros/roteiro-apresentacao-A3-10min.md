# Roteiro de fala (versão de 10 minutos): A3 · Catraca Universitária Inteligente na AWS

São **10 slides, em cerca de 9 minutos**, contando 2 min 30 s de demonstração. Sobra 1 minuto de folga para imprevistos. O texto é um guia: não precisa decorar.

| # | Slide | Tempo |
|---|---|---|
| 1 | Capa | 20 s |
| 2 | O problema | 40 s |
| 3 | Arquitetura na AWS | 1 min |
| 4 | Comunicação e decisão-chave | 1 min |
| 5 | DynamoDB | 45 s |
| 6 | Escalabilidade | 45 s |
| 7 | Responsabilidade compartilhada | 40 s |
| 8 | Controles de segurança | 50 s |
| 9 | Demonstração | 2 min 30 s |
| 10 | Conclusão | 30 s |

---

## 1 · Capa (20 s)

> Boa noite, eu sou o Andrey. A nossa A3 aplica uma arquitetura de microsserviços na AWS a um problema concreto: a **catraca de uma universidade**. Ela só libera o aluno com a matrícula ativa e a mensalidade em dia, e conta quem entra e quem sai.

## 2 · O problema (40 s)

> Hoje, cada campus tem um servidor local, que é um ponto único de falha. A catraca não sabe se o aluno pagou, e o sistema trava no pico de entrada dos turnos.
>
> O novo sistema precisa liberar só quem está em dia, registrar entradas e saídas, mostrar a ocupação em tempo real e escalar sozinho. As metas estão na faixa de baixo: responder à catraca em até **300 milissegundos**, aguentar **milhares de passagens por minuto** e operar em **duas zonas** da AWS.

## 3 · Arquitetura na AWS (1 min)

> Este é o diagrama da arquitetura. Todo o tráfego externo entra por um único ponto, o **Application Load Balancer**, protegido pelo WAF. O ALB roteia cada requisição pelo caminho para o serviço certo.
>
> Os **seis microsserviços** ficam em sub-redes privadas: Acesso, Cadastro, Financeiro, Registro, Notificação e Relatórios. Cada um roda no seu próprio grupo de instâncias EC2 com Auto Scaling, em duas zonas, e tem o **seu próprio banco**. Assim, um serviço pode cair sem derrubar os outros.
>
> À direita ficam o **SNS e o SQS**, que levam os eventos entre os serviços, e o **DynamoDB**, onde ficam os dados.

## 4 · Comunicação e decisão-chave (1 min)

> Os serviços conversam de duas formas. Por **HTTP**, quando alguém espera a resposta, como a catraca. E por **eventos nas filas**, quando o resultado pode vir depois, como gravar o histórico. A fila guarda as mensagens se um serviço cair.
>
> A decisão mais importante está no quadro laranja. O Acesso **não chama o Financeiro** a cada passagem; se chamasse, a queda do Financeiro pararia todas as catracas. Em vez disso, ele mantém uma cópia própria, a tabela **Elegibilidade**, atualizada por eventos. Validar o aluno vira uma única leitura no banco.
>
> O preço é a **consistência eventual**: depois de um pagamento, pode levar alguns segundos para a catraca liberar. Num controle de acesso, essa troca vale a pena.

## 5 · DynamoDB (45 s)

> Para os dados, escolhemos o **DynamoDB**, um banco NoSQL distribuído. Cada passagem é uma gravação pequena, e a catraca sempre busca o aluno pela carteirinha. Esse é exatamente o ponto forte do DynamoDB.
>
> Ele divide os dados sozinho entre vários servidores, escala no modo sob demanda e lê por chave em milissegundos. Também replica os dados em três zonas, com criptografia e backup. Cada serviço tem as suas tabelas, e as gravações são **idempotentes**: a mesma passagem nunca é contada duas vezes.

## 6 · Escalabilidade (45 s)

> O pico é previsível: é o início de cada turno. Por isso usamos duas políticas de Auto Scaling.
>
> A **agendada** sobe o número mínimo de instâncias antes do pico; o Acesso, por exemplo, passa a ter 8 às 6h30, 12h30 e 18h30. A **dinâmica** reage ao imprevisto, olhando as requisições por instância, o tamanho das filas ou a CPU.
>
> Além disso, as filas absorvem o pico sem perder passagens, e o **CloudWatch** dispara o escalonamento quando a latência ou a fila sobem. Os números ainda seriam calibrados com um teste de carga.

## 7 · Responsabilidade compartilhada (40 s)

> Na segurança, partimos do modelo de **responsabilidade compartilhada**. A AWS protege a nuvem em si: os data centers, o hardware, a rede e os serviços gerenciados. A universidade protege o que coloca na nuvem: as instâncias, as permissões, as regras de rede e a criptografia dos dados dos alunos, inclusive diante da LGPD.

## 8 · Controles de segurança (50 s)

> Os três pontos pedidos no enunciado são estes.
>
> No **controle de acesso**, cada serviço tem o seu próprio perfil no IAM, com o mínimo de permissões; o Acesso, por exemplo, não enxerga as mensalidades. E cada catraca tem o seu próprio certificado.
>
> Na **rede**, só o load balancer fica na parte pública, e os serviços ficam em sub-redes privadas, sem IP público.
>
> Na **criptografia**, os dados em trânsito vão por HTTPS e, em repouso, ficam criptografados com chaves do KMS.
>
> Na faixa de baixo está a **confiabilidade**: tudo roda em mais de uma zona, as filas têm fila de mensagens mortas, e a catraca tem um modo degradado: sem internet, ela valida o aluno pela última lista sincronizada.

## 9 · Demonstração (2 min 30 s)

**Antes de começar a apresentação:** deixe o painel aberto. No terminal, dentro de `catraca-sd`, rode `source .venv/bin/activate` e depois `python iniciar.py`. O painel abre em http://127.0.0.1:8000.

> Para mostrar funcionando, montamos uma simulação: cada microsserviço é um processo Python separado, na sua própria porta, conversando pela rede.

1. **Ana Souza → Passar cartão.**
   > A requisição vai ao ALB e ao Acesso, que faz uma leitura no banco, e a resposta volta. A faixa verde marca o momento em que a catraca recebeu a resposta. O que vem depois acontece pelas filas.
2. **Bruno Lima → Passar cartão → Pagar a mensalidade atrasada → Passar cartão de novo.**
   > Ele foi barrado por pendência. Agora ele paga: o Financeiro publica um evento, o Acesso atualiza a cópia dele, e o Bruno entra. Isso é a consistência eventual na prática.
3. **Simular falhas → derrubar `acesso-A` → passar dois cartões → religar.**
   > O ALB percebeu a falha e mandou tudo para o Acesso B. A catraca nem notou.

## 10 · Conclusão (30 s)

> Para concluir, a proposta atende aos quatro eixos do desafio: **microsserviços** com EC2 e ALB, **NoSQL** com o DynamoDB, **escalabilidade** com Auto Scaling e filas, e **segurança** com menor privilégio, rede privada e criptografia.
>
> A decisão central foi trocar a consistência imediata por disponibilidade e baixa latência. Obrigado, fico à disposição para perguntas.

---

## Se perguntarem

- **"E se o Financeiro cair?"** A catraca continua funcionando com a última situação conhecida de cada aluno, guardada na tabela Elegibilidade.
- **"Quanto tempo um pagamento leva para liberar?"** Alguns segundos, o tempo de o evento passar pela fila. É a consistência eventual.
- **"Como a mesma passagem não é contada duas vezes?"** Cada evento tem um `eventoId`, e a gravação só acontece se aquele registro ainda não existir.
- **"Por que EC2 e não contêineres?"** O enunciado pedia instâncias virtuais e balanceadores de carga. Migrar para contêineres, com o ECS, seria o próximo passo se o número de serviços crescer.
