# Entrada de produtos CD / Recebimento

Fluxo de operações logística, relacionadas a etapa de recebimento no CD (Centro de Distribuição) e seus vínculos com os sistemas que são da competência da squad de tecnologia logística.

❗ Nomenclaturas de interfaces GC:
* INT_E - GC para WMS
* INT_S - WMS para GC
* DET - Detalhe
* CAB - Cabeçalho

As etapas são:

1. (GCAN) Com a chegada do caminhão contendo os produtos do fornecedor 
2. (GCAN) Entrada das NFs
3. (GCAN) Autorização de desembarque
4. (GC) Input na interface `CTR_NOTA_FISCAL_RECEB` (essa é número 4, dps da autorização de desembarque)
5. (GC) Input `INT_E_CAB_NOTA_FISCAL` e `INT_E_DET_NOTA_FISCAL`
6. (WMS) Integração com criação das agendas e agrupamento
7. (WMS) Geração de etiquetas (Carros aguardando desembarque)
8. (WMS) Conferência pelo coletor
9. (WMS) CQ PENDENTE
10. (GC) Input `INT_S_CAB_NOTA_FISCAL` e `INT_S_DET_NOTA_FISCAL`
11. (WMS) Armazenagem 


## (GCAN) Com a chegada do caminhão contendo os produtos do fornecedor 
Com a chegada dos produtos no CD, o time de recebimento cria na tela `LG360F`/Guia de liberação a placa do caminhão (imagem abaixo). 
![image](https://user-images.githubusercontent.com/104908994/234868175-b3b6cc1e-cba9-46f1-9f66-9f4252da3bfd.png)
![image](https://user-images.githubusercontent.com/104908994/234868246-842edaac-d605-4ec3-945d-5ca0ae1bb70b.png)

## (GCAN) Entrada das NFs
Uma vez criada a placa, são dadas entradas nas NFs pela tela `RC101F` (imagem abaixo). Nesse processo é vinculada as NFs inputadas com a placa feita (guia de liberação) na tela anterior
![image](https://user-images.githubusercontent.com/104908994/234870850-376e74b2-ad8e-4e98-a4f1-5e7cc4532ab6.png)

## (GCAN) Autorização de desembarque
Tela `RC106F` realiza a autorização do desembarque. Nela é informada a placa, a tela traz as NFs vinculadas a ela e seleciona quais serão liberadas para autorizar o desembarque.

![image](https://user-images.githubusercontent.com/104908994/235224128-7256f48e-7897-448d-8c0d-a3f196aa0849.png)


## (GC) Input na interface `CTR_NOTA_FISCAL_RECEB`
Após o preenchimento e liberação da tela de vínculo, é inputado o registro na interface `CTR_NOTA_FISCAL_RECEB` (imagem abaixo). Lá é possível averiguar a placa e suas NFTs vinculadas. 
❗ (ID_PROCESSADO como funciona? Quais opções tem? ID_LOCAL_DES? Campos principais? ID_GUIA_LIB_GLB?)
![image](https://user-images.githubusercontent.com/104908994/234973089-4e5fb62c-d9fd-4b9d-bb88-de1d021d3947.png)

Exemplo de query pela NF e data de entrada:
```
SELECT
      ctr.ID_RECEBIDO,
      ctr.ID_PROCESSADO,
      ctr.*, ROWID
      FROM CTR_NOTA_FISCAL_RECEB ctr
      WHERE NU_NOTA IN &NOTA
      AND DT_ADDROW >= '01/03/2023'
```

## (GC) Input `INT_E_CAB_NOTA_FISCAL` e `INT_E_DET_NOTA_FISCAL`
Na sequência, as informações devem ser disponibilizadas para serem integradas no WMS, as de cabeçalho (CAB) e de detalhes (DET/itens)
`INT_E_CAB_NOTA_FISCAL` e `INT_E_DET_NOTA_FISCAL`. Essas informações são disponibilizadas nessas interfaces através do NiFi.
❗ (ID_PROCESSADO como funciona? Quais opções tem? CD_PRODUTO é o SKU?).
![image](https://user-images.githubusercontent.com/104908994/234973487-ba9e5840-754f-415a-ae8a-7562112d8bf8.png)
![image](https://user-images.githubusercontent.com/104908994/234973563-1be9b534-992e-4873-ab65-b4f78d1ceafc.png)

Obs: `NU_SEQ` comum entra as 2 tabelas

## (WMS) Integração com criação das agendas e agrupamento (Agrupamento de agendas por fornecedor)
Ao ser integrado no WMS, é gerada uma agenda para cada nota. Na tela `Consulta NF por produto` é possível visualizar a agenda vinculada com a NF e a placa do caminhão.
![image](https://user-images.githubusercontent.com/104908994/236006989-78acfd75-0209-4a4b-9512-bdbd2ec151c7.png)


Para facilitar a conferência, é feito um agrupamento das notas do mesmo fornecedor onde é criada uma agenda "mãe" com todas as notas. Tal agrupamento é realizado na tela 'Agrupamento de agendas por fornecedor'.
![image](https://user-images.githubusercontent.com/104908994/236008803-4c618027-0211-4080-8f47-a801a16ab510.png)

## (WMS) Geração de etiquetas (Carros aguardando desembarque)
Ao termino do agrupamento de agendas, é feito o processo de geração das etiquetas para ser feita a conferência. Na tela "Carros aguardando desembarque" localiza a agenda "mãe", ao selecionar a opção etiqueta, é mostrado todos os produtos dela e a quantidade para cada palett. Checando na tela se todos itens possuem endereços apresentados, é confirmado a geração de etiquetas.
![image](https://user-images.githubusercontent.com/104908994/236525678-17feb470-772e-458a-9148-8128a36d396f.png)
![image](https://user-images.githubusercontent.com/104908994/236525726-5aa7efd1-36bc-4ce8-a2d1-7e29c4dc94c6.png)

Etiqueta gerada
![image](https://user-images.githubusercontent.com/104908994/236527288-7c454412-6d80-4f07-9416-379d3adc14f2.png)

**Nota:**Possível perceber que no canto inferior do exemplo de etiqueta é apresentado a informação "incompleto". Tal informação mostra que o pallet em questão não completa todo o endereço no porta pallet.

## (WMS) Conferência pelo coletor
Conferente valida se os produtos e as quantidades nas NFs batem com o recebimento físico. Para isso é utilizado do coletor, na área de "Recebimento" bipando a etiqueta gerada e as etiquetas coladas pelo fornecedor nos produtos/caixas. Quando a caixa possui mais de 1 unidade do produto, mas 1 etiqueta, bipa a mesma e informa na tela do coletor a quantidade. Ao bipar o último produto, ou informar a quantidade na tela do coletor e bipar, os dados são limpados para iniciar a próxima etiqueta gerada.

![image](https://user-images.githubusercontent.com/104908994/236541795-85cb4380-1ed8-4ed0-9f3c-f0b7a589ea68.png)
![image](https://user-images.githubusercontent.com/104908994/236541283-16f411c1-ee5c-47c4-be53-48b779dba757.png)
![image](https://user-images.githubusercontent.com/104908994/236541593-8fab3e3c-8edd-4cd7-a447-71e70021391d.png)

**Nota:** é possível observar a tela "Consulta etiqueta recebida" para observar os as informações atreladas a etiqueta, como situação (ao término da conferência apresenta  "PALLET CONFERIDO", agenda, conferente, estoquista e etc.
![image](https://user-images.githubusercontent.com/104908994/236887785-532aae43-7cb2-4795-8b04-c4d123e6100b.png)

## (WMS) CQ PENDENTE
Ao realizar a impressão das etiquetas relacionadas a uma  agenda, na tela “Finalização CQ” ficará com status ‘150 - CQ PENDENTE’ até que seja finalizada.
![image](https://user-images.githubusercontent.com/104908994/236888933-704aa663-cd4a-4dcc-9d59-77c6bbe73b8c.png)

**Nota:** As abas detalhe controle qualidade, avaliação quesito e avaliação sub quesito só estarão populadas quando  quando o fornecedor passar pelo módulo da qualidade tradicional, ou parametrizado via sistema para tal.

## (GC) Input `INT_S_CAB_NOTA_FISCAL` e `INT_S_DET_NOTA_FISCAL`
Realizada a conferência no WMS, é feito o INSERT nas tabelas `INT_S_CAB_NOTA_FISCAL` e `INT_S_DET_NOTA_FISCAL` com as notas recebidas ou rejeitadas no WMS (por ex. cancelamento do desembarque). 
![image](https://user-images.githubusercontent.com/104908994/236908450-203db699-2da8-46e8-97a1-c6bf1198a10c.png)
![image](https://user-images.githubusercontent.com/104908994/236908501-962800dc-d5fe-43a7-a5ab-13a8cbe2ae9f.png)

Com a confirmação de que todas as NFs foram inputadas nessas tabelas, é realizado o processamento e recebimento das NFs, com os passos:

* Marcação do `NFT.DT_REC` com sysdate
* Criação de `TCE` (tabela de registro de movimentações contábeis) movimentando as peças do DA `ELP.IN_LOCAL_LES = ‘DA’` para RC `ELP.IN_LOCAL_LES = ‘RC’` 
* Criação de `TFE` (tabela de registro de movimentações físicas) movimentando as peças do local de RC `ELP.IN_LOCAL_LES = ‘RC’` para o `ELP/ELC.ID_LOCAL = 1` (RC de recebimento, área temporária para recebimento dos produtos que após alocados são transferidos para '1', marcação no GC para estoque "bom").

## (WMS) Armazenagem 
Formado o pallet, é bipado a etiqueta de recebimento que indica o endereço de alocação e gerado uma tarefa para alocação dos produtos.
Para utilizar o coletor nessa fase, é feito pelas telas movimento, armazenagem e bipa/inputa o número da etiqueta.

![image](https://github.com/Eduardo-D-TokStok/DOCS_LOG/assets/104908994/0f3d160b-8058-4c76-bc15-f010f4487841)
![image](https://github.com/Eduardo-D-TokStok/DOCS_LOG/assets/104908994/43690332-ff9f-424b-b8dc-4bd4b375ab23)

![image](https://github.com/Eduardo-D-TokStok/DOCS_LOG/assets/104908994/f167f84c-3bfe-4f4c-b8d5-c56152b7a2b4)

**Obs:** Sistema está parametrizado para armazenagem em endereços que podem ser completados.