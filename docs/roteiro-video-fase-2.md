# Roteiro do vídeo | Fase 2

Duração planejada: 14 minutos, dentro do limite de 15 do enunciado. As falas são um ponto de partida: adapte para o seu jeito de falar.

**Fio condutor:** a oficina da Fase 1 cresceu. Abriu novas unidades, recebe mais ordens e não pode depender de alguém publicando a aplicação na mão. O vídeo acompanha uma OS, a do Fiat Uno da Ana, e depois mostra o que mantém o sistema de pé quando chegam muitas outras.

| Tempo | Cena | O que a cena prova |
|---|---|---|
| 0:00–1:00 | 1. O problema | Por que a Fase 2 existe |
| 1:00–2:45 | 2. A arquitetura | Camadas, portas e infraestrutura |
| 2:45–7:00 | 3. A OS da Ana | APIs novas, webhook, fila e e-mail |
| 7:00–9:15 | 4. O deploy | Terraform, Kubernetes e publicação ao vivo |
| 9:15–11:30 | 5. O pico | Autoescala com HPA |
| 11:30–13:15 | 6. A entrega | Testes e CI/CD |
| 13:15–14:00 | 7. Fechamento | Resultado e limites |

O enunciado exige quatro demonstrações no vídeo: deploy da aplicação (cena 4), execução do CI/CD (cena 6), consumo das APIs (cena 3) e escalabilidade automática (cena 5). Se precisar cortar, preserve essas quatro.

## Antes de gravar

1. Suba o cluster e publique a aplicação seguindo [infra/README.md](../infra/README.md). Faça isso com antecedência, porque a criação do cluster é demorada para mostrar ao vivo.
2. Importe a [collection](api/oficina.postman_collection.json) e troque `baseUrl` para `http://localhost:30080`.
3. Preencha `adminSenha` e `webhookSegredo` com os outputs `admin_senha` e `webhook_segredo` do Terraform. Não mostre esses valores no vídeo.
4. Deixe a caixa de e-mail aberta em http://localhost:8025:

   ```powershell
   kubectl -n oficina port-forward svc/mailpit 8025:8025
   ```

5. Na collection, execute **Obter token**, **Criar serviço**, **Criar peça**, **Entrada de estoque** e **Abrir OS**. Essa primeira OS fica parada em Recebida e serve para mostrar a prioridade da fila na cena 3.
6. Apague os e-mails do Mailpit para começar com a caixa vazia.
7. Confira se o HPA mostra porcentagens, e não `<unknown>`:

   ```powershell
   kubectl -n oficina get hpa
   ```

8. Abra as abas: README, Postman, Mailpit, a última execução do workflow **Deploy** e dois terminais.
9. Ensaie a cena 5 uma vez. O tempo até surgirem novas réplicas depende da máquina.

## Cena 1. O problema (0:00–1:00)

**Tela:** topo do README.

> Olá, eu sou [nome], do grupo [grupo], e este é o Tech Challenge da Fase 2. Na Fase 1, a oficina passou a controlar suas ordens de serviço: o que o cliente autorizou e o que existe em estoque. Deu certo, e ela cresceu. Agora são novas unidades, picos de atendimento e nenhuma margem para publicar versão na mão. Vou seguir uma ordem do começo ao fim e depois mostrar como o sistema aguenta quando chegam muitas ao mesmo tempo.

## Cena 2. A arquitetura (1:00–2:45)

**Tela:** diagrama de componentes do README, depois as pastas de `src/` e o diagrama de infraestrutura.

> A aplicação tem quatro projetos. O domínio guarda as regras da ordem, do orçamento e do estoque, e não conhece banco, HTTP nem e-mail. A camada de aplicação coordena os casos de uso e define duas portas: uma para os dados e outra para avisar o cliente. A infraestrutura implementa as duas.

Abra `src/Oficina.Aplicacao/Ordens.cs` e mostre `IDadosOrdens` e `INotificadorStatus`.

> Foi essa separação que permitiu acrescentar o aviso por e-mail sem colocar SMTP dentro da regra de negócio.

Passe para o diagrama de infraestrutura.

> Em volta disso, o Terraform cria o cluster e o banco, e o Kubernetes mantém de duas a oito réplicas da API.

## Cena 3. A OS da Ana (2:45–7:00)

**Tela:** Postman, com o Mailpit ao lado.

| Ação | O que dizer |
|---|---|
| **Abrir OS** | "A Ana chega com o Uno. Em uma chamada só, envio cliente, veículo, serviço e peça. Quem não tem cadastro é criado aqui, e a resposta traz o ID da ordem e um código de acompanhamento." |
| Mailpit | "Ela já recebeu o primeiro aviso." |
| **Iniciar diagnóstico** e **Consultar status** | "O mecânico começa o diagnóstico, e o status pode ser consultado a qualquer momento." |
| **Emitir orçamento** | "O orçamento usa o que foi pedido na abertura: 80 reais do serviço e 40 do filtro, total de 120." |
| **Webhook** | "A Ana aprova por um aplicativo externo. O sistema dela chama o nosso webhook e assina o corpo com HMAC. Sem a assinatura correta, a resposta é 401." |
| **Webhook** de novo | "Sistemas externos reenviam mensagens. A mesma decisão é aceita de novo, sem reservar a peça duas vezes." |
| **Fila de ordens** | "Esta outra ordem chegou antes, mas a da Ana aparece primeiro porque está em execução. A fila segue a prioridade do status e, dentro dele, a mais antiga." |
| **Finalizar** e **Entregar** | "Ao finalizar, a peça reservada sai do estoque. Depois, o carro é entregue." |
| **Fila de ordens** | "A ordem entregue saiu da fila, mas continua disponível para consulta." |
| Mailpit | "E aqui está a história inteira na caixa da Ana: seis mudanças de status, seis e-mails." |

## Cena 4. O deploy (7:00–9:15)

**Tela:** pasta `infra/`, depois `k8s/` e o terminal.

> Esse ambiente não foi montado clicando em tela. O Terraform cria o cluster, o metrics-server, o banco com volume persistente e as senhas, que são geradas na hora e não vão para o Git.

Faça o deploy na frente da câmera, reaplicando os manifestos com a imagem local e acompanhando a troca dos pods:

```powershell
kubectl apply -k k8s/
kubectl -n oficina set image deployment/oficina-api api=oficina-api:local migracao=oficina-api:local
kubectl -n oficina rollout restart deployment/oficina-api
kubectl -n oficina rollout status deployment/oficina-api
kubectl -n oficina get pods,svc,hpa
```

> Os pods são trocados um a um, e a versão anterior só sai quando a nova está pronta. Os manifestos cuidam da aplicação. Antes de a API subir, um initContainer aplica as migrations. A readiness verifica também o banco, então um pod só recebe tráfego quando consegue atender. A liveness verifica apenas o processo, para que uma queda do banco não reinicie a API à toa.

Mostre os `requests` e as probes em `k8s/deployment.yaml`.

## Cena 5. O pico (9:15–11:30)

**Tela:** dois terminais lado a lado. Inicie primeiro o acompanhamento:

```powershell
kubectl -n oficina get hpa oficina-api -w
```

No outro terminal, gere a carga:

```powershell
kubectl -n oficina run carga --image=williamyeh/hey --restart=Never -- -z 90s -c 50 http://oficina-api/health/ready
```

> Segunda-feira de manhã, todas as unidades abrem juntas. Vou simular isso com 50 conexões simultâneas durante 90 segundos. O HPA compara o consumo com a meta, 60% de CPU ou 75% de memória, e pode acrescentar até dois pods a cada 30 segundos, com limite de oito.

Enquanto espera, mostre `k8s/hpa.yaml`. Quando o número de réplicas subir:

```powershell
kubectl -n oficina get pods
```

> Ninguém precisou intervir. Quando a carga passa, ele espera dois minutos e reduz um pod por minuto, para não ficar subindo e descendo a cada oscilação.

Não espere a redução no vídeo. Para repetir o teste, remova antes o pod anterior:

```powershell
kubectl -n oficina delete pod carga
```

## Cena 6. A entrega (11:30–13:15)

**Tela:** aba Actions, com a última execução do **Deploy** aberta.

> Falta tirar a publicação das mãos de alguém. Todo pull request passa por testes com PostgreSQL de verdade, cobertura mínima de 80% no domínio e auditoria de pacotes.

Abra os três jobs, na ordem.

> Depois do merge, a pipeline testa de novo, publica a imagem com a identificação do commit, cria o cluster e o banco com Terraform, aplica os manifestos e termina fazendo um login na API publicada. Se esse login falhar, o deploy falha.

Mostre o teste `Duas_ordens_disputam_a_ultima_peca_e_so_uma_reserva` em `tests/Oficina.Tests/ApiTests.cs`.

> Este teste importa ainda mais com várias réplicas: duas ordens disputam a última peça e só uma consegue. A garantia está no banco, não na memória de um processo.

## Cena 7. Fechamento (13:15–14:00)

**Tela:** diagrama do fluxo de deploy no README.

> A oficina começou esta fase com uma aplicação que funcionava. Termina com uma que recebe decisões de outros sistemas, avisa o cliente, cresce sob demanda e é publicada a cada merge. O cluster desta entrega roda em kind e é temporário na pipeline, para demonstrar o fluxo sem custo de nuvem. O próximo passo seria apontar os mesmos processos para um cluster gerenciado. O código e a documentação estão no repositório. Obrigado!

## Se algo falhar na gravação

| Problema | Saída |
|---|---|
| HPA mostra `<unknown>` | Aguarde o metrics-server coletar dados e confira `kubectl top pods -n oficina`. |
| As réplicas não sobem | Repita a carga com `-c 100` ou use um trecho gravado no ensaio. |
| Webhook responde 401 | Confira `webhookSegredo` na collection. O valor precisa ser o do cluster, não o do `.env`. |
| Requisições respondem 401 | O token dura 30 minutos. Execute **Obter token** de novo. |

## Depois de gravar

- [ ] O vídeo não mostra senha, token nem segredo.
- [ ] O vídeo tem no máximo 15 minutos e está no YouTube ou Vimeo, público ou não listado.
- [ ] O link abre em uma janela anônima.
- [ ] O link foi colocado no fim do README.
- [ ] O repositório foi compartilhado com o usuário `soat-architecture`.
- [ ] O PDF do portal do aluno tem o link do repositório, o desenho da arquitetura com os recursos escolhidos e o link do vídeo.
