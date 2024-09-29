O cliente da HAL nfcunlock_service_client, foi criado acessando o único método exportado pela HAL, getPass(). Seu funcionamento foi validado Com TAGs contendo diferentes valores na memória.

Foi notado também, que da forma como foi feita a integração entre FW, driver e biblioteca, se não aproximarmos uma TAG após executar o cliente, este irá ficar travado esperando a resposta. Esse comportamento pode impactar no funcionamento do App para as tarefas posteriores.

Não foi criado um App de teste apenas para o cliente da HAL, sendo escolhido criar um já integrando o Manager.

Aluno: Vinicius