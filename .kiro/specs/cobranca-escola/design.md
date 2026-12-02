# Design · Cobrança da escola (MVP)

Fonte: `requirements.md` (requisitos 1 a 7) e `canvas.md`.

## 1. Visão geral

```
Navegador (computador ou celular)
   │  app React (telas, leitura do Excel, mensagens, cálculos)
   │
   ├──► Supabase Auth ........ login por e-mail e senha
   ├──► Supabase Postgres .... cobranças, histórico, modelos, configuração
   │                           (Row Level Security: só usuárias liberadas)
   └──► WhatsApp (wa.me) ..... abre a conversa com o texto pronto; envio é manual
```

- **Sem servidor próprio.** O app roda no navegador e conversa direto com o Supabase. O Railway não é necessário no MVP.
- **O Excel é lido no navegador.** O arquivo nunca é enviado para a internet; só as linhas já validadas vão para o banco (requisito não funcional 3).
- **Publicação:** Vercel, a partir do repositório no GitHub, como na Aula 2.

## 2. Tecnologia

| Parte | Escolha | Por quê |
|---|---|---|
| Telas | React + TypeScript, criado com Vite | Padrão de mercado, roda bem na Vercel, o TypeScript pega erros antes de publicar |
| Estilo | CSS simples (um arquivo por tela) | Sem biblioteca extra para aprender |
| Rotas | React Router | Navegar entre login, cobranças, importar, painel e modelos |
| Ler Excel | `exceljs` | Lê `.xlsx` no navegador; mantida e sem as vulnerabilidades conhecidas da versão antiga do pacote `xlsx` no npm |
| Banco e login | Supabase (`@supabase/supabase-js`) | Banco Postgres e login prontos; é a ferramenta da mentoria |
| Gráfico do painel | `recharts` | Gráfico de linha mês a mês com poucas linhas de código |
| Testes | Vitest | Testa as regras (faixa, telefone, mensagens, taxas) sem abrir o navegador |

## 3. Telas

| Tela | Rota | Requisitos | Conteúdo |
|---|---|---|---|
| Login | `/login` | 1 | E-mail, senha, botão Entrar. Erro genérico "E-mail ou senha incorretos". |
| Cobranças | `/` | 3, 4, 5 | Quatro blocos (vence em breve, vence hoje, atraso inicial, atraso longo) com quantidade e total em R$. Busca por nome, filtro por status. Cada linha: aluno, responsável, valor, vencimento, dias de atraso, status, último contato, botões **Enviar no WhatsApp** e **Mudar status**. |
| Mensagem | janela sobre `/` | 4 | Texto pronto e editável, botão **Abrir no WhatsApp**. Aviso se o telefone for inválido. |
| Importar | `/importar` | 2 | Escolher arquivo, prévia com linhas válidas e linhas com problema (e motivo), botão **Confirmar importação**, resumo final (novas, atualizadas, com erro). |
| Painel | `/painel` | 7 | Cartões: inadimplência do mês atual × meta 10%, recuperação (famílias e R$), total em aberto, dias restantes dos 90. Gráfico mês a mês de inadimplência com a linha da meta. Tabela por mês: vencidas, pagas em dia, pagas em atraso, em aberto. |
| Modelos | `/modelos` | 6 | Os quatro textos, um por faixa, com a lista de campos aceitos e botão Salvar. |

Menu no topo: Cobranças · Importar · Painel · Modelos · Sair. Layout de uma coluna no celular.

## 4. Banco de dados (Supabase)

### `usuarias_permitidas`
| Coluna | Tipo | Observação |
|---|---|---|
| `user_id` | uuid, PK | id do usuário no Supabase Auth |
| `nome` | text | "Regina", "Assistente" |

As duas contas são criadas à mão no painel do Supabase. O cadastro público fica **desligado** (Auth → Providers → Email → "Allow new users to sign up" desmarcado).

### `cobrancas`
| Coluna | Tipo | Observação |
|---|---|---|
| `id` | uuid, PK | |
| `matricula` | text | obrigatório; código do aluno na planilha |
| `aluno` | text | obrigatório |
| `responsavel` | text | obrigatório |
| `telefone` | text | guardado só com dígitos, no formato `55DDD9XXXXXXXX` |
| `vencimento` | date | obrigatório |
| `valor` | numeric(10,2) | maior que zero |
| `metodo_pagamento` | text | ex.: Pix, boleto |
| `status` | text | `pendente`, `enviado`, `respondeu`, `prometeu_pagar`, `pago` |
| `ultimo_contato_em` | timestamptz | preenchido ao clicar em Enviar |
| `pago_em` | date | preenchido quando `status = pago` |
| `classificacao_pagamento` | text, gerada | `pago_em_dia` se `pago_em <= vencimento`, `pago_em_atraso` se maior, vazio se não pago |
| `criado_em`, `atualizado_em` | timestamptz | |

Regras no banco:
- `unique (matricula, vencimento)`: identifica a cobrança e permite atualizar na reimportação (req. 2.4).
- `check`: `status = 'pago'` exige `pago_em` preenchido, e o contrário.

### `historico_status`
| Coluna | Tipo |
|---|---|
| `id` | uuid, PK |
| `cobranca_id` | uuid → `cobrancas.id` |
| `status_anterior`, `status_novo` | text |
| `pago_em` | date (se houver) |
| `alterado_por` | uuid → `usuarias_permitidas.user_id` |
| `alterado_em` | timestamptz |

Preenchida por um trigger do banco a cada mudança de status (req. 5.6). "Desfazer pago" lê o último registro para voltar ao status anterior (req. 5.5).

### `modelos_mensagem`
| Coluna | Tipo |
|---|---|
| `faixa` | text, PK: `vence_em_breve`, `vence_hoje`, `atraso_inicial`, `atraso_longo` |
| `texto` | text |
| `atualizado_em` | timestamptz |

Começa com os quatro textos do canvas.

### `configuracao`
Uma linha só: `inicio_meta` (date), preenchida automaticamente na primeira importação e nunca mais alterada; `meta_inadimplencia` (0.10); `dias_meta` (90).

### Segurança (Row Level Security)
- RLS ligado em todas as tabelas.
- Política única: leitura e escrita só quando `auth.uid()` está em `usuarias_permitidas`.
- O app usa apenas a chave pública (`anon`) do Supabase, guardada em variáveis de ambiente (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`) no `.env.local` (fora do Git) e nas configurações da Vercel. A chave `service_role` **nunca** entra no app nem no repositório.
- O repositório é público: o `.gitignore` inclui `.env*`, e nenhuma planilha real entra no Git.

## 5. Regras de negócio (funções puras, testadas)

Todas as datas usam o fuso `America/Sao_Paulo`. `hoje` é a data local.

### Faixa (req. 2.5, 3.1)
`dias = hoje − vencimento`, só para cobranças não pagas:
| Condição | Faixa |
|---|---|
| `-3 ≤ dias ≤ -1` | vence em breve |
| `dias = 0` | vence hoje |
| `1 ≤ dias ≤ 14` | atraso inicial |
| `dias ≥ 15` | atraso longo |
| `dias < -3` | fora da lista (ainda não é hora de contatar) |

### Telefone (req. 4.5)
Remove tudo que não é dígito, tira `0` ou `55` do início, e aceita só celular: DDD (2 dígitos) + `9` + 8 dígitos. Resultado `55` + 11 dígitos. Qualquer outra coisa é inválida e desabilita o botão.

### Mensagem (req. 4.1, 6.3)
Campos aceitos: `{responsavel}`, `{aluno}`, `{valor}` (formato `1.234,56`), `{vencimento}` (`dd/mm/aaaa`), `{dias_atraso}`, `{metodo}`. Ao salvar um modelo, qualquer outro `{...}` gera aviso.

### Link do WhatsApp (req. 4.2)
`https://wa.me/<telefone>?text=<mensagem codificada com encodeURIComponent>`, aberto em nova aba. O app não envia nada sozinho.

### Taxas do painel (req. 7)
Para cada mês `M` (pelo mês do vencimento), considerando cobranças com vencimento em `M` e `vencimento ≤ hoje`:
- **Vencidas** = todas essas cobranças.
- **Em atraso** = as que não foram pagas em dia (`classificacao ≠ pago_em_dia`).
- **Inadimplência de M** = em atraso **e ainda não pagas** ÷ vencidas.
- **Recuperação de M (famílias)** = pagas em atraso ÷ em atraso.
- **Recuperação de M (R$)** = soma do valor das pagas em atraso ÷ soma do valor das em atraso.
- Denominador zero → "sem dados" (req. 7.5).
- **Dias restantes da meta** = `inicio_meta + 90 − hoje`, mínimo 0.

Os números são calculados no navegador a partir das cobranças (volume de uma escola cabe com folga).

## 6. Importação (req. 2)

1. Ler a primeira aba do `.xlsx` com `exceljs`.
2. Localizar as colunas pelo cabeçalho, sem diferenciar maiúsculas, acentos e espaços (ex.: "Vencimento", "vencimento ", "VENCIMENTO"). A matrícula é reconhecida como "matrícula", "matricula" ou "código do aluno". Faltando alguma → recusar e listar quais (req. 2.2).
3. Validar cada linha: matrícula (não vazia), telefone (regra acima), vencimento (data do Excel ou `dd/mm/aaaa`), valor (número > 0, aceita `R$` e vírgula). Linha inválida vai para a lista de problemas com o motivo (req. 2.3).
4. Mostrar a prévia. Ao confirmar, gravar com `upsert` por `(matricula, vencimento)`, atualizando só os campos da planilha (inclusive nome e telefone, se mudaram) e preservando `status`, `ultimo_contato_em` e `pago_em` (req. 2.4).
5. A coluna "dias de atraso" é lida mas ignorada; o app recalcula (req. 2.5).
6. Se `configuracao.inicio_meta` estiver vazio, gravar a data de hoje.

## 7. Erros e avisos

| Situação | O que a usuária vê |
|---|---|
| Sem internet ou Supabase fora | "Não foi possível salvar. Verifique a internet e tente de novo." Nada é perdido na tela. |
| Sessão expirada | Volta para o login. |
| Arquivo que não é `.xlsx` | "Envie um arquivo Excel (.xlsx)." |
| Telefone inválido | Botão desabilitado com o motivo. |

Nenhuma mensagem de erro ou `console.log` inclui nome ou telefone (req. não funcional 4).

## 8. Testes

- **Automáticos (Vitest):** faixa (cada limite: −4, −3, −1, 0, 1, 14, 15), telefone (com/sem 55, com 0, fixo, curto), preenchimento de mensagem e campos desconhecidos, leitura de cabeçalhos da planilha, taxas do painel (incluindo denominador zero e pago em dia × em atraso).
- **Manual com a assistente:** uma planilha de teste com dados fictícios, passando pelo fluxo completo: importar → enviar pelo WhatsApp para um número próprio → marcar pago → conferir o painel.

## 9. Decisões e riscos

1. **Identificação por matrícula + vencimento.** A matrícula não muda quando o nome é digitado diferente, então a reimportação atualiza a cobrança certa. Se a mesma planilha tiver duas linhas com a mesma matrícula e o mesmo vencimento, a importação aponta a duplicidade e não grava nenhuma das duas.
2. **Inadimplência por mês de vencimento (confirmado pela Regina).** Um pagamento atrasado feito depois reduz a inadimplência daquele mês de vencimento, e não do mês em que foi pago.
3. **WhatsApp manual.** O `wa.me` depende do WhatsApp instalado ou do WhatsApp Web aberto. O envio automático fica para a Fase 2.
4. **Coluna de matrícula:** na planilha da escola ela se chama "matricula". O app também aceita "matrícula" e "código do aluno".
