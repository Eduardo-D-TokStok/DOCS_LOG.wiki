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
Ao termino do agrupamento de agendas, é feito o processo de geração das etiquetas para ser feita a conferência. Na tela "Carros aguardando desembarque" localiza a agenda "mãe", ao selecionar a opção etiqueta, é mostrado todos os produtos dela e a quantidade para cada palete. Checando na tela se todos itens possuem endereços apresentados, é confirmado a geração de etiquetas.
![image](https://user-images.githubusercontent.com/104908994/236525678-17feb470-772e-458a-9148-8128a36d396f.png)
![image](https://user-images.githubusercontent.com/104908994/236525726-5aa7efd1-36bc-4ce8-a2d1-7e29c4dc94c6.png)

