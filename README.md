# A3 · Sistemas Distribuídos: Catraca Universitária Inteligente na AWS

Este repositório reúne a entrega da A3 da disciplina de Sistemas Distribuídos (trilha AWS Cloud Foundations). O trabalho propõe uma arquitetura de microsserviços na AWS para as catracas de uma universidade. A catraca:

- valida a matrícula e a mensalidade do aluno;
- conta entradas e saídas;
- escala sozinha no pico de cada turno.

## Conteúdo

| Pasta | O que tem |
|---|---|
| [`documentacao/`](documentacao) | Documento técnico da A3, em PDF e Word: diagrama da arquitetura, escolha do banco NoSQL, escalabilidade e segurança |
| [`apresentacao/`](apresentacao) | Slides em PDF, roteiros de fala e o código-fonte dos slides |
| [`catraca-sd/`](catraca-sd) | Simulação em Python da arquitetura, com painel web didático |

### Documentação

- [`A3_Sistemas_Distribuidos_Catraca.pdf`](documentacao/A3_Sistemas_Distribuidos_Catraca.pdf): documento técnico para leitura.
- [`A3_Sistemas_Distribuidos_Catraca.docx`](documentacao/A3_Sistemas_Distribuidos_Catraca.docx): o mesmo documento em Word.

### Apresentação

- [`slides-A3-catraca.pdf`](apresentacao/slides-A3-catraca.pdf): os 10 slides da apresentação.
- [`roteiros/roteiro-apresentacao-A3-10min.md`](apresentacao/roteiros/roteiro-apresentacao-A3-10min.md) (e o [PDF](apresentacao/roteiros/roteiro-apresentacao-A3-10min.pdf)): o que falar em cada slide, em cerca de 9 minutos.
- [`roteiros/roteiro-apresentacao-A3-versao-longa.md`](apresentacao/roteiros/roteiro-apresentacao-A3-versao-longa.md): roteiro da primeira versão, com 16 slides e cerca de 15 minutos.
- [`slides-fonte/`](apresentacao/slides-fonte): o código-fonte dos slides, criados no Claude. São um `deck.json`, um `deck.css` e um HTML por slide.
- [`painel-demonstracao.png`](apresentacao/painel-demonstracao.png): print do painel usado no slide de demonstração.

## Arquitetura em resumo

- **Entrada única:** um Application Load Balancer (com Route 53 e WAF) roteia as requisições por caminho.
- **Seis microsserviços independentes:** Acesso, Cadastro, Financeiro, Registro de Passagens, Notificação e Relatórios. Cada um roda em EC2 com Auto Scaling, em duas Zonas de Disponibilidade, e tem o seu próprio banco no DynamoDB.
- **Comunicação:** HTTP quando alguém espera a resposta; eventos no SNS e no SQS quando o resultado pode vir depois.
- **Decisão-chave:** o Acesso valida a passagem com **uma única leitura** na tabela `Elegibilidade`. Essa tabela é uma visão materializada, atualizada por eventos do Cadastro e do Financeiro. Com isso, o sistema ganha latência baixa e tolerância a falhas, ao custo de uma consistência eventual de alguns segundos.
- **Segurança:** modelo de responsabilidade compartilhada, IAM com menor privilégio, sub-redes privadas, TLS em trânsito e KMS em repouso.

## Como rodar a simulação

Requer Python 3.10 ou superior.

```bash
cd catraca-sd
python3 -m venv .venv
source .venv/bin/activate          # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
python iniciar.py
```

O painel abre em **http://127.0.0.1:8000**. Cada microsserviço sobe como um processo separado, na sua própria porta, e o painel anima o caminho de cada requisição: chamadas HTTP, leituras e gravações no banco, eventos nas filas e a resposta ao cliente. Detalhes e roteiro de demonstração estão em [`catraca-sd/README.md`](catraca-sd/README.md).

## Autor

Andrey de Freitas Souza
