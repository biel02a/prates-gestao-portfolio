# Prates Gestão | Portfólio

Criei o Prates Gestão para facilitar a administração dos imóveis da minha família. A ideia é simples: abrir o imóvel e achar o contrato, o valor cobrado e o comprovante certo sem precisar procurar em várias conversas.

## O que o app resolve

- **Imóveis e contratos:** organiza moradores por unidade, guarda contratos em PDF e mantém o histórico de locações.
- **Cobranças e pagamentos:** separa aluguel e consumo; registra pagamento, comprovante e recibo.
- **Portal do morador:** mostra as próprias cobranças e permite enviar comprovantes. Quando está sem internet, o app pode guardar o envio para concluir depois.
- **Agenda:** reúne vencimentos, fins de contrato e manutenções. A versão Android 1.0.1 também oferece desbloqueio biométrico opcional.

## Exemplo de uso

![Diagrama com dados fictícios: Casa 02, cobrança de luz paga e comprovante anexado.](docs/exemplo-de-fluxo.svg)

*Ilustração do fluxo, não é uma captura de tela do aplicativo. Todos os dados são fictícios.*

## Arquitetura em um minuto

O app usa **Flutter e Dart**. A interface e a navegação ficam separadas dos módulos de contratos, cobranças e agenda. No servidor, **Supabase e PostgreSQL** cuidam da autenticação, dos dados e das permissões por organização. Contratos e comprovantes ficam em armazenamento privado.

No portal, o app guarda cobranças já consultadas e comprovantes pendentes em **SQLCipher**, no próprio aparelho. A consulta offline depende de uma sessão previamente verificada e ainda válida. O app retoma o envio quando a mesma conta volta a ficar online.

## Sobre esta página

Este repositório público é a vitrine do projeto. O código do aplicativo e os instaladores usados pela família ficam no repositório privado.

**Gabriel Prates**
