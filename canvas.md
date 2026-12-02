# Canvas do app · Cobrança da escola

## 1. Problema
A assistente de cobrança gasta 30% do dia cobrando, uma a uma, as famílias em atraso (30% delas todo mês), por WhatsApp e e-mail.

## 2. Para quem
- **Assistente de cobrança:** usa no dia a dia. Tem facilidade com planilha e computador.
- **Dona da escola (Regina):** acompanha a situação geral.

## 4. Dados
## 3. Fluxo principal
1. A assistente abre o app e sobe a planilha Excel de mensalidades.
2. O app separa as famílias por situação: vence em breve, vence hoje ou atrasada.
3. Para cada família, o app mostra a mensagem certa, já preenchida com os dados dela.
4. A assistente clica em "Enviar no WhatsApp", que abre o WhatsApp com o texto pronto, e aperta enviar.
5. Ela marca o status: enviado, respondeu, prometeu pagar ou pago. A Regina vê o painel com o resumo, incluindo a **taxa de recuperação** (quem estava em atraso e pagou).

Colunas da planilha: nome do aluno, responsável, telefone, vencimento, dias de atraso, valor da parcela, método de pagamento.
Dados gerados pelo app: status de cada cobrança, data do último contato e data do pagamento.
- **Baixa:** a assistente marca "pago" no app.
- **Onde fica:** banco de dados (Supabase), com login só para a Regina e a assistente (LGPD).

## 5. Fora do escopo (MVP)
- Envio automático pelo WhatsApp (API oficial da Meta) e agente de IA respondendo os pais
- Envio por e-mail
- Gerar link de pagamento ou boleto
- Integração com banco, Pix ou sistema financeiro
- Uso por várias escolas

## 6. Como saber que deu certo
- Inadimplência cair de 30% para 10%.
- Prazo: **90 dias** a partir do início do uso do app
- **Taxa de inadimplência** no painel, mês a mês, para acompanhar o ritmo até a meta.
- **Taxa de recuperação** no painel, por mês, em número de famílias e em R$:
  pagos no mês ÷ em atraso no mês. Conta todos os pagamentos; separar "pagou após mensagem" fica para depois.

## Mensagens (sugestão)
- **Lembrete (3 dias antes):** Olá, {responsavel}! Tudo bem? Passando para lembrar que a mensalidade de {aluno}, no valor de R$ {valor}, vence em {vencimento}. O pagamento pode ser feito por {metodo}. Qualquer dúvida, estamos à disposição. 😊
- **Dia do vencimento:** Olá, {responsavel}! A mensalidade de {aluno} (R$ {valor}) vence hoje, {vencimento}. Se já pagou, desconsidere esta mensagem. Obrigada!
- **Atraso (1 a 14 dias):** Olá, {responsavel}, tudo bem? Não identificamos o pagamento da mensalidade de {aluno}, vencida em {vencimento} (R$ {valor}, {dias_atraso} dias em atraso). Pode ter sido só um esquecimento! Se precisar do boleto ou da chave Pix de novo, é só responder aqui.
- **Atraso (15 dias ou mais):** Olá, {responsavel}. A mensalidade de {aluno}, vencida em {vencimento}, está em aberto há {dias_atraso} dias (R$ {valor}). Gostaríamos de conversar para encontrar a melhor forma de regularizar. Podemos combinar um horário?
