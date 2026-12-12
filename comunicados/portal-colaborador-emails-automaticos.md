# E-mails automáticos do Portal do Colaborador · revisão da Comunicação

> **Rascunho. Nada foi alterado no CRM.** Origem: `lib/portalColaborador/emails.ts` (textos) e
> `lib/portalColaborador/servico.ts` (assuntos), no repositório `pedrocavali/crm-rh-camino`,
> marcados `[REVISAR COM COMUNICAÇÃO]`. Depois de aprovado aqui, a sala CRM troca os textos e tira a marca.

- **Remetente:** Pessoas Camino School <pessoas@caminoschool.com.br>
- **Variáveis mantidas:** `{primeiro nome}` e `{código}`

---

## 1. Código de acesso (primeiro acesso e "Esqueci a senha")

**Hoje**
- Assunto: `Seu código de acesso: {código}`
- Texto: "Olá, {primeiro nome}! Use o código abaixo para criar a sua senha do Portal do Colaborador: {código}.
  Ele vale por 10 minutos e só pode ser usado uma vez. O RH nunca pede este código."

**Proposta**

**Assunto:** Seu código do Portal do Colaborador
**Pré-cabeçalho:** Use em até 10 minutos para criar ou trocar sua senha.

> Olá, {primeiro nome}!
>
> Use o código abaixo para criar ou trocar a sua senha do Portal do Colaborador:
>
> **{código}**
>
> Ele vale por **10 minutos** e só pode ser usado uma vez.
>
> **Não compartilhe este código.** O RH nunca pede o seu código nem a sua senha, nem por telefone, nem por WhatsApp.
>
> ---
> *Camino School · Portal do Colaborador*
> *Não pediu este código? Pode ignorar este e-mail: sua senha continua a mesma. Se receber outros sem ter pedido, avise o RH em pessoas@caminoschool.com.br.*

**Por que mudou**
- **O código saiu do assunto.** O assunto aparece na notificação do celular, até com a tela bloqueada;
  com o código ali, qualquer pessoa ao lado vê. Ele fica só no corpo do e-mail.
- **"criar ou trocar"**: o mesmo e-mail serve para o primeiro acesso e para "Esqueci a senha"; antes, quem esqueceu lia "criar".
- **"Não compartilhe"** em destaque: é o golpe mais comum com código por e-mail.
- **Rodapé**: "Se você não pediu, avise o RH" assustava sem dizer o que fazer. Agora diz que nada muda
  (sem o código, ninguém troca a senha) e quando vale avisar. `[A CONFIRMAR COM O CRM: pedir um código não altera nem bloqueia a senha atual]`

---

## 2. Senha alterada

**Hoje**
- Assunto: `Sua senha do Portal do Colaborador foi alterada`
- Texto: "Olá, {primeiro nome}! A senha do seu Portal do Colaborador acabou de ser criada ou trocada.
  Se foi você, está tudo certo. Se não foi você, fale com o RH na hora."

**Proposta**

**Assunto:** Sua senha do Portal do Colaborador foi definida
**Pré-cabeçalho:** Se foi você, está tudo certo.

> Olá, {primeiro nome}!
>
> A senha do seu Portal do Colaborador acabou de ser criada ou trocada.
>
> **Foi você?** Está tudo certo, não precisa fazer nada.
>
> **Não foi você?** Fale com o RH agora mesmo pelo pessoas@caminoschool.com.br, para a gente proteger o seu acesso.
>
> ---
> *Camino School · Portal do Colaborador*
> *Este é um aviso automático de segurança.*

**Por que mudou**
- **Assunto "foi definida"** cobre os dois casos (primeira senha e troca); "alterada" confundia quem acabou de criar.
- **"Foi você? / Não foi você?"** em duas linhas: a pessoa acha a sua situação de relance, no celular.
- **"Fale com o RH na hora"** ganhou o canal (o e-mail) e o motivo. Sem prometer prazo de resposta.
- **Rodapé próprio**: o rodapé atual ("Se você não pediu este e-mail, avise o RH") não serve aqui, porque ninguém
  "pede" este aviso. `[PARA A SALA CRM: hoje o rodapé é o mesmo nos dois e-mails, vindo da moldura; precisa virar um parâmetro]`

---

## Observações para a sala CRM (não são texto)

- Visual: a moldura atual usa laranja/vermelho/roxo próximos da marca. Sugestão: as cores oficiais
  (`#F7A600`, `#E6007E`, `#8E1F8F`) e o cabeçalho "Pessoas." do canal, como em `comunicados/email-senha-ponto.js`.
- Os dois e-mails devem continuar sem nenhum dado além do primeiro nome (nada de CPF, nem link com token).
