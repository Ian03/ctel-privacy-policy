# Declaracoes Para Google Play Console - CTEL Cliente

Use este arquivo como base para preencher o Play Console. Ele deve permanecer consistente com a Politica de Privacidade e com o comportamento real do app na versao publicada.

> Observacao importante: parte das telas da Central depende de integracao com os sistemas
> autenticados da CTEL. Ajuste as respostas de "Seguranca dos dados" conforme o que a versao
> enviada realmente faz (ver secao "Dois cenarios" no final).

## Conteudo Do App

- Contem anuncios: Nao.
- Publico-alvo recomendado: adultos (assinantes titulares).
- App de noticias: Nao.
- App governamental: Nao.
- App de saude: Nao.
- App financeiro: Nao (exibe 2a via/boletos do proprio assinante, mas nao processa pagamentos no app).
- Jogo/apostas/dinheiro real: Nao.
- Conteudo gerado por usuarios: Nao.

## Permissoes

- Internet: acessar a Central do Assinante da CTEL.
- O app NAO usa localizacao, camera, microfone, contatos, SMS, call log, biometria de sistema,
  VPN, instalacao de pacotes ou permissao de overlay.

## Seguranca Dos Dados (Data Safety)

Dados que o app pode tratar:

- Identificadores pessoais: CPF/CNPJ informado no login para autenticacao.
- Informacoes pessoais do assinante (nome, telefone, e-mail, endereco): exibidas a partir dos
  sistemas da CTEL, quando integrado.
- Informacoes financeiras: 2a via, boletos e faturas do proprio assinante, apenas para consulta.

Compartilhamento:

- O app nao compartilha dados com terceiros para publicidade ou marketing.
- Ao acionar o suporte, o app pode abrir o WhatsApp ou o navegador do dispositivo por acao do usuario.

Seguranca em transito:

- A comunicacao com os sistemas da CTEL ocorre por conexao segura (HTTPS).

Exclusao:

- O usuario pode sair da conta pelo app (remove o login local).
- A exclusao de dados cadastrais mantidos pela CTEL pode ser solicitada pelos canais de atendimento.
- URL de solicitacao de exclusao (se exigida): use a mesma pagina da Politica de Privacidade.

## Criptografia E Leis De Exportacao Dos EUA

- O app usa apenas criptografia padrao de transporte (HTTPS) para proteger a comunicacao.
- Nao implementa VPN, comunicacao secreta, anonimato de rede, criptomoeda nem ferramenta de
  seguranca ofensiva.
- Resposta tipica ao formulario de exportacao: isento (usa apenas criptografia padrao/exempt).

## Dois Cenarios (ajuste conforme a versao enviada)

1. Versao ainda SEM integracao com a API da CTEL (apenas login local + telas + WhatsApp):
   - "Dados coletados": nenhum dado e enviado para servidores do desenvolvedor.
   - "Dados armazenados no dispositivo": CPF/CNPJ para manter a sessao.
   - Marque que os dados NAO saem do dispositivo, exceto por acao manual (abrir WhatsApp).

2. Versao COM integracao a Central da CTEL:
   - "Dados coletados/transmitidos": CPF/CNPJ e dados cadastrais/financeiros do proprio assinante,
     para funcionalidade do app, transmitidos com seguranca e nao compartilhados com terceiros.

Sempre descreva o comportamento REAL da versao que for publicada.
