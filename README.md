<img src="img/capa.svg" width="100%" alt="Do contrato assinado ao financeiro: integração entre Assine Bem e Conta Azul, com portal web">

Quando o cliente assina o contrato na Assine Bem, o cadastro e o contrato dele aparecem sozinhos no Conta Azul. Um portal web cuida do envio, do acompanhamento e do resumo financeiro.

O sistema está em produção. Este repositório apresenta o projeto; **o código é privado**.

**Quer usar na sua empresa?** Escreva para [contato.odle@odle-x.com.br](mailto:contato.odle@odle-x.com.br).

## O problema

Quem vende por contrato costuma digitar os mesmos dados duas vezes: no contrato e depois no financeiro. No caminho surgem erros de digitação, cadastros repetidos e contratos assinados que ninguém lançou.

## Como funciona

<img src="img/fluxo.svg" width="100%" alt="Fluxo entre portal, Assine Bem, cliente final, integração e Conta Azul">

## O portal

As imagens são do portal real, com dados fictícios.

<img src="img/historico.png" width="100%" alt="Histórico com a situação de cada contrato enviado">

**Histórico:** quem assinou, quem falta e se o contrato já foi criado no Conta Azul.

<table>
<tr>
<td width="50%"><img src="img/enviar.png" alt="Formulário de envio do contrato"><br><b>Envio</b><br><sub>Basta informar quem assina. Valor, produto e vencimento já vêm configurados no modelo.</sub></td>
<td width="50%"><img src="img/detalhe.png" alt="Detalhe de um documento assinado"><br><b>Detalhe do documento</b><br><sub>Dados de quem assinou e a linha do tempo da assinatura.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/resumo.png" alt="Resumo de assinaturas, contratos e vendas"><br><b>Resumo</b><br><sub>Taxa de assinatura, contratos ativos, vendas e valores a receber.</sub></td>
<td width="50%"><img src="img/pendencias.png" alt="Lista de contratos sem assinatura"><br><b>Pendências</b><br><sub>Contratos parados e há quantos dias.</sub></td>
</tr>
</table>

<p align="center"><img src="img/celular.png" width="300" alt="Histórico do portal no celular"><br><sub>O portal também funciona no celular e pode ser instalado como aplicativo.</sub></p>

## Desafios resolvidos

- **Números de contrato repetidos.** Com vários contratos ao mesmo tempo, o Conta Azul podia aceitar o mesmo número duas vezes. Um contador próprio no banco passou a reservar cada número. No teste, cerca de 45 criações simultâneas não geraram nenhuma repetição.
- **Clientes duplicados.** Dois avisos da mesma assinatura podiam chegar juntos. Agora só o primeiro é processado, e o CPF é procurado antes de criar um cadastro.
- **Falhas nas APIs.** Se o contrato não puder ser criado na hora, o sistema tenta de novo a cada 10 minutos, até 5 vezes, e mostra o motivo no portal.
- **Contratos com mais de um signatário.** Só a parte principal gera cliente e contrato. As demais apenas assinam.

## Segurança

- Cada empresa acessa somente os próprios dados. Quem define a empresa é o servidor, a partir do login.
- O login exige verificação em duas etapas.
- Há dois perfis: administrador e operador, que só acompanha.

## Tecnologias

| Parte | Usado |
|---|---|
| Portal | Next.js, React, TypeScript, Tailwind CSS, shadcn/ui |
| Integração | Supabase Edge Functions (Deno, TypeScript) |
| Banco de dados | PostgreSQL, com regras de acesso por linha e tarefas agendadas |
| Hospedagem | Vercel e Supabase |

## Contato

Desenvolvido por [Eldo Farias](https://github.com/EldoFarias): [contato.odle@odle-x.com.br](mailto:contato.odle@odle-x.com.br)

<sub>Todos os direitos reservados. Projeto independente, sem vínculo oficial com a Conta Azul ou a Assine Bem. As marcas pertencem aos seus donos.</sub>
