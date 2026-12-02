# Requisitos · Cobrança da escola (MVP)

## Introdução

App web para a assistente de cobrança da escola enviar, com um clique, mensagens de lembrete e de cobrança pelo WhatsApp às famílias, a partir da planilha Excel de mensalidades. O app registra o status de cada cobrança e mostra à dona da escola um painel com inadimplência e taxa de recuperação.

**Meta do produto:** reduzir a inadimplência de 30% para 10% em 90 dias, contados a partir do primeiro uso do app (primeira importação de planilha).

**Fonte:** `canvas.md`.

## Glossário

- **Cobrança:** uma mensalidade de um aluno, identificada por matrícula do aluno + vencimento. Cada aluno tem um único responsável e um único telefone.
- **Usuária:** a Regina (dona da escola) ou a assistente de cobrança.
- **Faixa:** grupo da cobrança conforme a data de hoje: *vence em breve* (1 a 3 dias antes), *vence hoje*, *atraso inicial* (1 a 14 dias) ou *atraso longo* (15 dias ou mais).
- **Taxa de inadimplência do mês:** cobranças vencidas no mês e não pagas ÷ cobranças vencidas no mês.
- **Pago em dia / pago em atraso:** classificação automática feita pelo sistema ao registrar o pagamento. *Pago em dia* quando a data do pagamento é igual ou anterior ao vencimento; *pago em atraso* quando é posterior.
- **Taxa de recuperação do mês:** cobranças *pagas em atraso* no mês ÷ cobranças em atraso no mês. Calculada em número de famílias e em R$.

## Requisitos

### Requisito 1 · Acesso restrito

**História:** Como dona da escola, quero que só eu e a assistente acessemos o app, para proteger os dados das famílias e dos alunos (LGPD).

**Critérios de aceite**
1. QUANDO uma pessoa sem login abrir o app, ENTÃO o sistema DEVE mostrar apenas a tela de login.
2. QUANDO uma usuária cadastrada entrar com e-mail e senha corretos, ENTÃO o sistema DEVE mostrar a lista de cobranças.
3. QUANDO alguém tentar entrar com e-mail não cadastrado ou senha errada, ENTÃO o sistema DEVE recusar o acesso e mostrar uma mensagem de erro, sem dizer qual dos dois está errado.
4. O sistema NÃO DEVE permitir que pessoas criem conta sozinhas. Apenas as duas usuárias previstas têm acesso.
5. QUANDO a usuária clicar em "Sair", ENTÃO o sistema DEVE encerrar a sessão e voltar à tela de login.

### Requisito 2 · Importar a planilha

**História:** Como assistente de cobrança, quero subir a planilha Excel de mensalidades, para não digitar os dados de novo.

**Critérios de aceite**
1. QUANDO a assistente enviar um arquivo `.xlsx` com as colunas matrícula, nome do aluno, telefone, responsável, vencimento, dias de atraso, valor da parcela e método de pagamento, ENTÃO o sistema DEVE importar cada linha como uma cobrança e mostrar quantas foram importadas.
2. QUANDO faltar alguma coluna obrigatória, ENTÃO o sistema DEVE recusar o arquivo e dizer quais colunas faltam.
3. QUANDO uma linha tiver matrícula, telefone, vencimento ou valor inválido ou vazio, ENTÃO o sistema DEVE importar as demais linhas e listar as linhas com problema e o motivo.
4. QUANDO a planilha trouxer uma cobrança que já existe (mesma matrícula e mesmo vencimento), ENTÃO o sistema DEVE atualizar os dados da planilha sem apagar o status, as datas de contato e a data de pagamento já registrados.
5. O sistema DEVE calcular a faixa a partir do vencimento e da data de hoje, sem depender da coluna "dias de atraso".

### Requisito 3 · Lista de cobranças por faixa

**História:** Como assistente de cobrança, quero ver as famílias separadas por faixa, para saber quem contatar hoje e com qual mensagem.

**Critérios de aceite**
1. QUANDO a assistente abrir a lista, ENTÃO o sistema DEVE agrupar as cobranças não pagas nas faixas *vence em breve*, *vence hoje*, *atraso inicial* e *atraso longo*, mostrando a quantidade e o valor total de cada uma.
2. O sistema DEVE mostrar, em cada cobrança, aluno, responsável, valor, vencimento, dias de atraso, status e data do último contato.
3. QUANDO a assistente filtrar por status ou buscar por nome do aluno ou do responsável, ENTÃO o sistema DEVE mostrar só as cobranças que atendem ao filtro.
4. O sistema NÃO DEVE mostrar na lista principal as cobranças com status *pago*.

### Requisito 4 · Mensagem pronta e envio pelo WhatsApp

**História:** Como assistente de cobrança, quero uma mensagem pronta para cada família e enviar com um clique, para não digitar mensagem por mensagem.

**Critérios de aceite**
1. O sistema DEVE escolher o modelo de mensagem conforme a faixa da cobrança e preencher responsável, aluno, valor, vencimento, dias de atraso e método de pagamento.
2. QUANDO a assistente clicar em "Enviar no WhatsApp", ENTÃO o sistema DEVE abrir o WhatsApp (Web ou aplicativo) na conversa com o telefone do responsável, com a mensagem já escrita, sem enviá-la sozinho.
3. QUANDO a assistente clicar em "Enviar no WhatsApp", ENTÃO o sistema DEVE registrar a data do contato e mudar o status para *enviado*, se ainda estiver *pendente*.
4. QUANDO a assistente editar o texto antes de enviar, ENTÃO o sistema DEVE usar o texto editado só naquele envio, sem mudar o modelo.
5. QUANDO o telefone não tiver formato válido de celular brasileiro, ENTÃO o sistema DEVE desabilitar o botão e avisar o motivo.

### Requisito 5 · Status da cobrança e baixa do pagamento

**História:** Como assistente de cobrança, quero marcar o andamento de cada cobrança, para saber em que pé está cada família.

**Critérios de aceite**
1. O sistema DEVE permitir os status *pendente*, *enviado*, *respondeu*, *prometeu pagar* e *pago*.
2. QUANDO a assistente marcar uma cobrança como *pago*, ENTÃO o sistema DEVE registrar a data do pagamento (por padrão, hoje, com opção de alterar).
3. QUANDO a data do pagamento for igual ou anterior ao vencimento, ENTÃO o sistema DEVE classificar a cobrança como *pago em dia*; QUANDO for posterior, ENTÃO o sistema DEVE classificar como *pago em atraso*. A assistente não escolhe essa classificação.
4. QUANDO a assistente alterar a data do pagamento, ENTÃO o sistema DEVE refazer a classificação.
5. QUANDO a assistente desfizer um *pago* marcado por engano, ENTÃO o sistema DEVE apagar a data do pagamento e voltar ao status anterior.
6. O sistema DEVE guardar o histórico de mudanças de status de cada cobrança, com data e usuária.

### Requisito 6 · Modelos de mensagem

**História:** Como dona da escola, quero ajustar os textos das mensagens, para que tenham o tom da escola.

**Critérios de aceite**
1. O sistema DEVE vir com os quatro modelos do canvas, um por faixa.
2. QUANDO a usuária editar e salvar um modelo, ENTÃO o sistema DEVE usar o novo texto nas próximas mensagens daquela faixa.
3. QUANDO o modelo tiver um campo desconhecido entre chaves, ENTÃO o sistema DEVE avisar antes de salvar e indicar os campos aceitos.

### Requisito 7 · Painel de resultados

**História:** Como dona da escola, quero ver inadimplência e recuperação mês a mês, para saber se vamos chegar a 10% em 90 dias.

**Critérios de aceite**
1. O sistema DEVE mostrar a taxa de inadimplência de cada mês, junto com a meta de 10%.
2. O sistema DEVE mostrar a taxa de recuperação de cada mês em número de famílias e em R$.
3. O sistema DEVE mostrar, por mês, quantas cobranças foram *pagas em dia* e quantas foram *pagas em atraso*.
4. O sistema DEVE mostrar o total em aberto (R$) e a quantidade de cobranças em cada faixa e em cada status.
5. QUANDO não houver cobranças vencidas no mês, ENTÃO o sistema DEVE mostrar "sem dados" no lugar da taxa, sem dividir por zero.
6. O sistema DEVE mostrar os dias que faltam para o fim do prazo de 90 dias, contados a partir da data da primeira importação.

## Fora do escopo (MVP)

- Envio automático pelo WhatsApp (API oficial da Meta) e agente de IA respondendo os pais
- Envio por e-mail
- Gerar link de pagamento ou boleto
- Integração com banco, Pix ou sistema financeiro
- Uso por várias escolas
- Separar quem pagou depois de receber mensagem pelo app

## Requisitos não funcionais

1. O app DEVE funcionar no navegador do computador e do celular.
2. Os dados DEVEM ficar no Supabase, com acesso permitido só às usuárias logadas.
3. O app NÃO DEVE guardar o arquivo Excel original depois da importação.
4. O app NÃO DEVE expor telefones ou nomes em logs ou em links públicos.

## Decisões

1. **Vence em breve:** 1 a 3 dias antes do vencimento.
2. **Pagamento:** a assistente marca *pago*; o sistema classifica sozinho em *pago em dia* ou *pago em atraso*.
3. **Responsável:** um único responsável e um único telefone por aluno.
4. **Identificação:** a planilha tem matrícula do aluno; ela identifica a cobrança junto com o vencimento.
5. **Início dos 90 dias:** data da primeira importação de planilha no app.
