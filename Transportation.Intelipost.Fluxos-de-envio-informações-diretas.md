# Escopo:
Visando redução de custos, devido ao serviço da Intelipost ser bem oneroso, iniciou-se estudos e desenvolvimentos para reduzir ou deixar de utilizar o serviço em questão.
Tais ações utilizam-se da estratégia de que as transportadoras possuem APIs de envio e consumo de informações, sendo necessário adaptações nossas e de outras squads para tanto utilização definitiva, deixando de utilizar totalmente a Intelipost, quando para utilização mista (por exemplo em períodos da virada parcial ou de pilotos) onde parcialmente usamos do serviço e parcialmente enviando informações diretas para as transportadoras.

[Milestone](https://github.com/tksolution-com-br/JIRA_LOG/milestone/41)

## Levantamento das adaptações:

[#1488](https://github.com/tksolution-com-br/JIRA_LOG/issues/1488)

* Consideramos que vamos manter a estrutura da `WITO` (`WS_INTELIPOS_ORDER`) para armazenar todos os pedidos que devem ser enviados para transportadora ou Intelipost.
* Criação de tabela para cadastrar as transportadoras que terão envio direto.
* Avalado as informações do JSON da VIA LOG e verificado que nosso processo atual já tem todas as informações disponíveis - Planilha "Troca_Intelipost_transportadoraVIA.xlsx" com a referencia do nome dos campos.
* Contempladas as alterações no NIFI para gerar e envio do JSON de acordo com a transportadora
* Já descrito as alterações na Package `PCK_INTELIPOST` (criação e seleção das informações do JSON) e validação da troca de situações

https://drive.google.com/drive/folders/1VBF9gScjBMn2neJtVzkGwoRKbkufhhjg

## GC

Tabelas utilizadas para saber quais transportadoras serão passadas as informações diretamente, assim como os parâmetros para utilização das APIs:

* `GC.T_TRANSP_ENVIO_DIRETO`  - Cadastro de transportadoras que recebem dados de coleta sem intermedio da intelipost
* `T_CONFIG_ACCESS_API` - Configuração de acesso das APIs
* `WS_INTELIPOST_ORDER` - Dados capturados do pedido de envio INTELIPOST **

** nós vamos continuar utilizando a estrutura como centralizadora dos pedidos envolvidos no fluxo de Entrega Terceirizada
