# Diagrama de Casos de Uso


[Link para acessar diagrama de casos de uso pelo draw.io](https://drive.google.com/file/d/15mNJXEn8XbbqlVIbf74l2bSVK1eZjo2C/view?usp=drive_link)


**Imagem diagrama dos casos de uso:**

<img width="836" height="736" alt="Diagrama_Casos_De_Uso_ATT_2 drawio" src="https://github.com/user-attachments/assets/479bf740-8715-47ee-8e70-992861d21b59" />


## Descrição dos Casos de Uso

👥 Atores

•	Cliente;

•	Administrador;

•	ANCINE.

**📌 UC_01 – Cadastrar cliente**

- **Atores:** Cliente

- **Descrição:** Permitir que um novo cliente se cadastre no sistema.

**Fluxo Principal**

      1 - Cliente acessa a opção de cadastro;

      2 - Sistema solicita os dados do cliente;

      3 - Cliente informa os dados solicitados;

      4 - Cliente confirma as informações;

      5 - Sistema registra o cliente no banco de dados;

      6 - Sistema confirma o cadastro.

**Fluxo Secundário**

<ins>FS1 - Dados inválidos</ins>

      2.1 - Sistema informa dados incompletos ou inválidos;

      2.2 - Cliente corrige os dados.

<ins>FS2 - Cadastro repetido</ins> 

      4.1 - Sistema informa que já há um cadastro com os dados do cliente;

      4.2 - Cliente seleciona a opção de login.

<ins>FS3 - Criar conta fidelidade</ins>

      1.1 - Cliente acessa a opção de criar conta fidelidade;

      1.2 - Sistema cadastra cliente como fiel;

      1.3 - Sistema informa os benefícios que um fiel pode ter;

      1.4 - Cliente confirma o cadastro;

**📌 UC_02 – Realizar login**

- **Atores:** Cliente

- **Descrição:** Permitir que o cliente acesse a sua conta no sistema para utilizar os serviços disponíveis, como: consultar filmes disponíveis em cartaz, compra de ingresso, reserva de assentos, etc.

**Fluxo Principal**

      1 - Cliente acessa a opção de login;

      2 - Sistema solicita credenciais;

      3 - Cliente informa e-mail e senha;

      4 - Sistema valida as credenciais;

      5 - Sistema autentica o cliente e libera acesso.

**Fluxo Secundário**

<ins>FS1 - Credenciais inválidas</ins>

      4.1 - Sistema identifica credenciais incorretas;

      4.2 - Sistema informa o erro de autenticação;

      4.3 - Cliente pode tentar novamente.

<ins>FS2 - Redefinir Senha</ins>

     3.1 - Cliente seleciona a opção “Esqueci minha senha”;

     3.2 - Sistema faz envia um código para o e-mail cadastrado;
  
     3.3 - Cliente informa o código;

     3.4 - Sistema permite a redefinição de senha.

**📌 UC_03 – Comprar ingresso**

- **Atores:** Cliente

- **Descrição:** Permitir que o cliente realize a compra de um ingresso para uma sessão de cinema. Fazendo sua reserva de assento, podendo utilizar os benefícios de fidelidade, ingresso de valor de meia-entrada, etc.

**Fluxo Principal**

       1 - Cliente consulta catálogo de filmes;

       2 - Sistema informa lista de filmes em cartaz;

       3 - Cliente escolhe filme;

       4 - Cliente escolhe o dia e horário da sessão;

       5 - Cliente escolhe o assento disponível;

       6 - Cliente confirma as informações;
 
       7 - Sistema informa o valor da compra;

       8 - Cliente realiza a compra;

      9 - Cliente seleciona opção de “Obter ingresso virtual”;

      10 - Sistema confirma a compra ao cliente;

      11 - Sistema registra a venda do ingresso;
 
      12 - Cliente obtém o ingresso.

**Fluxos Secundários**

<ins>FS1 – Ingresso impresso</ins>

      9.1 - Cliente seleciona a opção “Obter ingresso impresso”;

<ins>FS2 – Ingresso gratuito (Programa Fidelidade)</ins>

      7.1 - Sistema informa que o cliente tem direito a um ingresso gratuito por ser seu mês de aniversário;

      7.2 - Sistema fornece a opção de aplicar o benefício;

      7.3 - Cliente aplica o benefício;

      7.4 - Sistema recalcula o valor da compra;

<ins>FS3 – Assento Especial (Programa Fidelidade)</ins>

       5.1 - Sistema informa que o cliente tem direito a escolher o(s) assento(s) especiais pela compra antecipada de 2 dias;

       5.2 - Sistema desbloqueia disponibilidade dos assentos especiais;

<ins>FS4 – Meia entrada (Estudante/Professor)</ins>

      7.1 - Cliente seleciona a opção de meia-entrada;

      7.2 - Sistema solicita identificação de registro na unidade educacional (RA);

      7.3 - Cliente confirma os dados;

      7.4 - Sistema recalcula o valor da compra;

<ins>FS5 – Meia entrada (Idoso)</ins>

      7.1 – Sistema informa o cliente que ele tem direito a meia entrada por conta do benefício do Idoso;

      7.2 - Cliente confirma o benefício;

      7.3 - Sistema recalcula o valor da compra;
