```
Acessar o EC2 via AWS console

Vá para o console do EC2 > Instances (Instâncias).
  2. Selecione a instância i-038c7c602ec20f75f.
  3. Clique no botão Connect (Conectar) no canto superior direito.
  4. Escolha a aba Session Manager e clique no botão laranja Connect.
  5. Um terminal Linux abrirá diretamente no navegador. Nele, você pode rodar:
    # Alterna para o usuário ubuntu
    sudo su - ubuntu

    # Navega até o diretório da aplicação
    cd /home/ubuntu/app

    # Confere os arquivos e permissões criados
    ls -la
    cat .env
    cat docker-compose.yml
```

```

### Opção 2: Se preferir o painel completo (Modo Avançado)                                                                                                                                                                            
                                                                                                                                                                                                                                        
  Se depois de clicar em Configurar endereçamento você quiser ver e controlar todas as entradas da tabela de DNS:                                                                                                                       
                                                                                                                                                                                                                                        
  1. Na mesma tela de DNS, clique em Modo Avançado (ou Configurar Zona DNS).                                                                                                                                                            
  2. O Registro.br vai exibir um aviso dizendo que você passará a gerenciar a zona DNS diretamente. Pode confirmar.                                                                                                                     
  3. Agora aparecerá a tabela de registros com o botão Nova Entrada (ou Adicionar Record):                                                                                                                                              
      • 1ª Entrada (Domínio principal monetizai.app.br):                                                                                                                                                                                
          • Campo Nome: deixe em branco                                                                                                                                                                                                 
          • Tipo: selecione A                                                                                                                                                                                                           
          • Dados/IP: digite 34.237.7.83                                                                                                                                                                                                
          • Clique em salvar/adicionar.                                                                                                                                                                                                 
      • 2ª Entrada (Subdomínio www.monetizai.app.br):                                                                                                                                                                                   
          • Campo Nome: digite www                                                                                                                                                                                                      
          • Tipo: selecione A                                                                                                                                                                                                           
          • Dados/IP: digite 34.237.7.83                                                                                                                                                                                                
          • Clique em salvar/adicionar.                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  4. Por fim, clique no botão verde Salvar alterações no topo da tabela.  

```