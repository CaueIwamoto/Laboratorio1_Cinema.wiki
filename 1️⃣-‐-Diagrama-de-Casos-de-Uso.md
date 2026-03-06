# Diagrama de Casos de Uso


[Link para acessar diagrama de casos de uso pelo draw.io](https://drive.google.com/file/d/15mNJXEn8XbbqlVIbf74l2bSVK1eZjo2C/view?usp=drive_link)


**Imagem diagrama dos casos de uso:**

<img width="948" height="441" alt="Diagrama_Casos_De_Uso_ATT drawio(1)" src="https://github.com/user-attachments/assets/07e8b39c-cba0-4f1a-899f-b2d2a9a09a7d" />

## Descrição dos Casos de Uso

**👥 Atores**
- Cliente;
- Programa Administrador IA;
- ANCINE.

### 📌 UC_01 – Cadastrar cliente
**Atores:** Cliente

**Descrição:** Permitir que um novo cliente se cadastre no sistema.

**Fluxo Principal**

1 - Cliente acessa a opção de cadastro;

2 - Sistema solicita os dados do cliente;

3 - Cliente informa os dados solicitados;

4 - Sistema valida as informações;

5 - Sistema registra o cliente no banco de dados;

6 - Sistema confirma o cadastro.


**Fluxo Secundário**

**FS1 - Dados inválidos**

      3.1 - Cliente informa dados incompletos ou inválidos;

      4.1 - Sistema informa erro e solicitação correção;

      5.1 - Cliente corrige os dados e o fluxo retorna ao passo 4 do Fluxo Principal.


### 📌 UC_02 – Criar conta fidelidade
**Atores:** Cliente

**Descrição:** Permitir que um cliente realize o cadastro de uma conta no Programa de Fidelidade.

**Fluxo Principal**

1 - Cliente realiza cadastro no sistema;

2 - Cliente escolhe participar do Programa de Fidelidade;

3 - Sistema registra o cliente no Programa de Fidelidade;

4 - Sistema confirma a criação da conta fidelidade.


**Fluxo Secundário**

**FS1 - Cliente não deseja participar do Programa de Fidelidade**

     2.1 - Cliente opta por não participar do programa;

     3.1 - Sistema finaliza o cadastro normalmente sem criar a conta fidelidade.

### 📌 UC_03 – Realizar login

**Atores:** Cliente

**Descrição:** Permitir que o cliente acesse a sua conta no sistema para utilizar os serviços disponíveis, como: consultar filmes disponíveis em cartaz, compra de ingresso, reserva de assentos, etc.

**Fluxo Principal**

1 - Cliente acessa a opção de login;

2 - Sistema solicita credenciais;

3 - Cliente informa e-mail e senha;

4 - Sistema valida as credenciais;

5 - Sistema autentica o cliente e libera acesso.


**Fluxo Secundário**

**FS1 - Credenciais inválidas**

      4.1 - Sistema identifica credenciais incorretas;

      5.1 - Sistema informa o erro de autenticação;

      6.1 - Cliente pode tentar novamente.


### 📌 UC_04 – Comprar ingresso

**Atores:** Cliente

**Descrição:** Permitir que o cliente realize a compra de um ingresso para uma sessão de cinema. Fazendo sua reserva de assento, podendo utilizar os benefícios de fidelidade, ingresso de valor de meia-entrada, etc.

**Fluxo Principal**

1 - Cliente seleciona o filme;

2 - Sistema apresenta sessões disponíveis;

3 - Cliente escolhe a sessão desejada;

4 - Cliente seleciona o assento;

5 - Sistema verifica a disponibilidade de assento;

6 - Cliente confirma compra;

7 - Sistema processa a compra;

8 - Sistema registra a venda do ingresso;

9 - Sistema confirma a compra ao cliente.

**Fluxos Secundários**

**FS1 - Assento indisponível**

      5.1 - Sistema detecta que o assento escolhido pelo cliente já foi reservado;

      6.1 - Sistema informa indisponibilidade;

      7.1 - Cliente escolhe outro assento.

**FS2 - Falha na confirmação da compra**

      7.2 - Ocorre falha na confirmação de compra;

      8.1 - Sistema cancela a operação;

      9.1 - Sistema informa o erro ao cliente.

### 📌 UC_05 – Conceder meia-entrada

**Atores:** Cliente

**Descrição:** Aplicar desconto de ingresso meia-entrada quando o cliente possuir o direito ao benefício.

**Fluxo Principal**

1 - Cliente inicia a compra do ingresso;

2 - Sistema verifica se o cliente possui direito à meia-entrada;

3 - Cliente informa categoria de benefício (estudante, idoso ou professor);

4 - Sistema valida a elegibilidade;

5 - Sistema aplica o desconto no valor do ingresso;

6 - Sistema continua o processo de compra.

**Fluxos Secundários**

**FS1 - Cliente não possui direito**

      2.1 - Sistema verifica que o cliente não possui direito à meia-entrada;
      3.1 - Sistema mantém o valor integral do ingresso;
      4.1 - Fluxo retorna para o processo normal de compra.

**FS2 - Comprovação inválida**

      4.2 - Sistema identifica comprovação inválida;
      5.2 - Sistema informa erro e solicita uma nova comprovação.

### 📌 UC_06 – Consultar filmes em cartaz

**Atores:** Cliente

**Descrição:** Permitir que o cliente visualize os filmes disponíveis.

**Fluxo Principal**

1 - Cliente acessa a opção de consulta de filmes;

2 - Sistema consulta os filmes disponíveis;

3 - Sistema exibe lista de filmes em cartaz;

4 - Cliente visualiza informações dos filmes e sessões.

**Fluxo Secundário**

**FS1 - Nenhum filme disponível**

      2.1 - Sistema não encontra filmes cadastrados;

      3.1 - Sistema informa que não há filmes em cartaz no momento.

### 📌 UC_07 – Gerenciar sessões

**Atores:** Programa Administrador IA

**Descrição:** Permitir ao administrador gerenciar as sessões de filmes das salas de cinema.

**Fluxo Principal**

1 - Administrador acessa o módulo de gerenciamento das sessões;

2 - Sistema exibe sessões existentes;

3 - Administrador cria, altera ou remove sessões;

4 - Sistema valida as alterações;

5 - Sistema registra as informações atualizadas.

**Fluxo Secundário**

**FS1 - Conflito de horário**

      4.1 - Sistema identifica conflito entre sessões;
 
      5.1 - Sistema informa erro ao administrador;

      6.1 - Administrador ajusta o horário.

### 📌 UC_08 – Enviar relatório por e-mail

**Atores:** Programa Administrador IA, ANCINE

**Descrição:** Permitir o envio dos relatórios, que são feitos pelo administrador, para a ANCINE.

**Fluxo Principal**

1 - Administrador gera relatório sobre vendas, renda obtida, términos das sessões, reservas/vendas para auditoria e quantidade de vendas de ingressos de meia-entrada;

2 - Administrador prepara o envio por e-mail;

3 - Administrador envia o relatório para a ANCINE;

4 - ANCINE recebe o relatório.

**Fluxo Secundário**

**FS1 - Falha no envio**

      3.1 - Ocorre erro no envio do e-mail;

      3.2 - Sistema registra a falha;

      3.3 - Administrador tenta reenviar o relatório.

### 📌 UC_09 – Gerar lista de filmes disponíveis

**Atores:** ANCINE, Programa Administrador IA

**Descrição:** Permitir que a ANCINE disponibilize a lista oficial de filmes que podem ser exibidos nos cinemas. Tudo isto enviado para o Administrador.

**Fluxo Principal**

1 - ANCINE gera a lista oficial de filmes;

2 - Administrador recebe a lista de filmes;

3 - Administrador armazena as informações;

4 - Administrador disponibiliza os filmes aos cinemas.

**Fluxo Secundário**

**FS1 - Falha na atualização de lista**

      2.1 - Administrador não consegue atualizar a lista;

      3.1 - Administrador registra o erro;

      2.2 - Administrador tenta novamente atualizar a lista