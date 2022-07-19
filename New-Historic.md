# SIGA NEW HISTORIC
**função utilizada para registrar feitos no SIGA**

`` ela está localizada em modules/functions_wordpress.php e exportada em sc_conexao``

## Como utilizar?

* Importa o arquivo sc_conexao
* Chame a função newHistoric e passe os paramêtros: $titulo_historico, $acao, $cliente, $recrutador, $recrutador_anterior

Chave                                  | Valor                                                                 |
| -------------------------------------- | --------------------------------------------------------------------- |
| **titulo_historico**                   | Aqui normalmente vem o nome do cliente + ação executada. Mas fica a critério de cada caso |
| **acao**                               | Ação executada no momento. Exemplo: distrato, transferência                               |
| **$recrutador e $recrutador_anterior** | Parâmetros utilizados para declarar o recrutador anterior e o seu atual em caso de transferências. Em caso de não utilidade, deixe o valor como ''.

`` Após a execução da função, ela já pega automáticamente o usuário logado que executou a tarefa com o comando: ``

`$current_user = wp_get_current_user();`
