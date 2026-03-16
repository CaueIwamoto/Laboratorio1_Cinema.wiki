# Diagrama de Casos de Uso


[Link para acessar diagrama de casos de uso pelo draw.io](https://drive.google.com/file/d/15mNJXEn8XbbqlVIbf74l2bSVK1eZjo2C/view?usp=drive_link)


**Imagem diagrama dos casos de uso:**

<img width="767" height="678" alt="Casos_De_Uso_ drawio" src="https://github.com/user-attachments/assets/cfc8ef60-1ea4-42e1-82b2-df2dd132a2fc" />


## Descrição dos Casos de Uso

**👥 Atores**

•	Cliente;

•	Administrador;

•	ANCINE.

**📌 UC_01 – Cadastrar cliente**

- **Atores:** Cliente

- **Descrição:** Permitir que um novo cliente se cadastre no sistema.

**Fluxo Principal**

      1 - Cliente acessa a opção de cadastro cliente;

      2 - Sistema solicita os dados do cliente;

      3 - Cliente informa os dados solicitados;

      4 - Cliente confirma as informações;

      5 - Sistema registra o cliente no banco de dados;

      6 - Sistema confirma o cadastro.

**Fluxo Secundário**

- <ins>FS1 - Dados inválidos</ins>

      2.1 - Sistema informa dados incompletos ou inválidos;

      2.2 - Cliente corrige os dados.

- <ins>FS2 - Cadastro repetido</ins> 

      4.1 - Sistema informa que já há um cadastro com os dados do cliente;

      4.2 - Cliente seleciona a opção de login.

- <ins>FS3 - Criar conta fidelidade</ins>

      1.1 - Cliente acessa a opção de criar conta fidelidade;

      1.2 - Sistema cadastra cliente como fiel;

      1.3 - Sistema informa os benefícios que um fiel pode ter;

      1.4 - Cliente confirma o cadastro.

**📌 UC_02 – Realizar login cliente**

- **Atores:** Cliente

- **Descrição:** Permitir que o cliente acesse a sua conta no sistema para utilizar os serviços disponíveis, como: consultar filmes disponíveis em cartaz, compra de ingresso, reserva de assentos, etc.

**Fluxo Principal**

      1 - Cliente acessa a opção de login;

      2 - Sistema solicita credenciais;

      3 - Cliente informa e-mail e senha;

      4 - Sistema valida as credenciais;

      5 - Sistema autentica o cliente e libera acesso.

**Fluxo Secundário**

- <ins>FS1 - Credenciais inválidas</ins>

      4.1 - Sistema identifica credenciais incorretas;

      4.2 - Sistema informa o erro de autenticação;

      4.3 - Cliente pode tentar novamente.

- <ins>FS2 - Redefinir Senha</ins>

      3.1 - Cliente seleciona a opção “Esqueci minha senha”;

      3.2 - Sistema faz envia um código para o e-mail cadastrado;
  
      3.3 - Cliente informa o código;

      3.4 - Sistema permite a redefinição de senha;
    
      3.5 - Cliente informa nova senha;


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

- <ins>FS1 – Ingresso impresso</ins>

      9.1 - Cliente seleciona a opção “Obter ingresso impresso”;

- <ins>FS2 – Ingresso gratuito (Programa Fidelidade)</ins>

      7.1 - Sistema informa que o cliente tem direito a um ingresso gratuito por ser seu mês de aniversário;

      7.2 - Sistema fornece a opção de aplicar o benefício;

      7.3 - Cliente aplica o benefício;

      7.4 - Sistema recalcula o valor da compra.

- <ins>FS3 – Assento Especial (Programa Fidelidade)</ins>

       5.1 - Sistema informa que o cliente tem direito a escolher o(s) assento(s) especiais pela compra antecipada de 2 dias;

       5.2 - Sistema desbloqueia disponibilidade dos assentos especiais.

- <ins>FS4 – Meia entrada (Estudante/Professor)</ins>

      7.1 - Cliente seleciona a opção de meia-entrada;

      7.2 - Sistema solicita identificação de registro na unidade educacional (RA);

      7.3 - Cliente confirma os dados;

      7.4 - Sistema recalcula o valor da compra.

- <ins>FS5 – Meia entrada (Idoso)</ins>

      7.1 – Sistema informa o cliente que ele tem direito a meia entrada por conta do benefício do Idoso;

      7.2 - Cliente confirma o benefício;

      7.3 - Sistema recalcula o valor da compra.


**📌 UC_04 – Gerar Lista Oficial de Filmes**

- **Atores:** ANCINE

- **Descrição:** Permitir que a ANCINE disponibilize a lista oficial de filmes que podem ser exibidos nos cinemas.

**Fluxo Principal**

      1 - ANCINE seleciona os filmes a serem lançados oficialmente;

      2 - ANCINE gera o documento;

      3 - ANCINE valida o documento;

      4 - ANCINE envia a lista para o Administrador mensalmente.

**Fluxos Secundários**

- <ins>FS1 – Erro na geração</ins>

      2.1 - Documento sofre erro de processamento;

      2.2 - ANCINE informa o Administrador que haverá atraso no envio;

      2.3 – ANCINE regulariza o erro.

- <ins>FS2 – Erro de validação</ins> 

      3.1 - ANCINE encontra uma inconsistência de informação no documento;

      3.2 - ANCINE informa o Administrador que haverá atraso no envio;

      3.3 - ANCINE regulariza o erro.

**📌 UC_05 – Cadastrar Administrador**

- **Atores:** Administrador 

- **Descrição:** Permitir que um novo administrador se cadastre no sistema.

**Fluxo Principal**

      1 - Administrador acessa a opção de cadastro de administrador;

      2 - Sistema solicita os dados do administrador;

      3 - Administrador informa os dados solicitados;

      4 - Sistema solicita credencial do administrador para verificação oficial CRA;

      5 - Administrador informa o dado solicitado;

      6 - Administrador confirma o código; 

      7 - Sistema confirma o cadastro.

**Fluxo Secundário**

- <ins>FS1 - Dados inválidos</ins>

      3.1 | 5.1 - Sistema informa dados incompletos ou inválidos;

      3.2 | 5.2 - Administrador corrige os dados. 

- <ins>FS2 - Cadastro repetido</ins>

      3.1 - Sistema informa que já há um cadastro com os dados do administrador;

      3.2 - Administrador seleciona a opção de login.

**📌 UC_06 – Realizar Login Administrador**

- **Atores:** Administrador

- **Descrição:** Permitir que um administrador realize o login no sistema.

**Fluxo Principal**

      1 - Administrador acessa a opção de login;

      2 - Sistema solicita credenciais;

      3 - Administrador informa e-mail e senha e credencial;

      4 - Sistema valida os dados;

      5 - Sistema autentica o administrador e libera acesso.

**Fluxo Secundário**

- <ins>FS1 - Credenciais inválidas</ins>

      3.1 - Sistema identifica dados incorretas;

      3.2 - Sistema informa o erro de autenticação;

      3.3 - Administrador pode tentar novamente.

- <ins>FS2 - Redefinir Senha</ins>

      3.1 - Administrador seleciona a opção “Esqueci minha senha”;

      3.2 - Sistema faz envia um código para o e-mail cadastrado;

      3.3 - Administrador informa o código;

      3.4 - Sistema permite a redefinição de senha;

      3.5 - Cliente informa nova senha.

**📌 UC_07 – Gerenciar Sessões**

- **Atores:** Administrador

- **Descrição:** Permitir ao administrador gerenciar as sessões de filmes das salas de cinema.

**Fluxo Principal**

      1 - Administrador acessa o módulo de gerenciamento das sessões;

      2 - Sistema exibe sessões existentes;

      3 - Administrador cria, altera ou remove sessões;

      4 - Administrador confirma nova sessão;

      5 - Sistema valida as alterações;

      6 - Sistema registra as informações atualizadas.

**Fluxo Secundário**

- <ins>FS1 - Conflito de horário</ins>

      3.1 - Sistema identifica conflito entre sessões;

      3.2 - Sistema informa erro ao administrador;

      3.3 - Administrador ajusta o horário.

- <ins>FS2 - Conflito de filme</ins>

      3.1 - Sistema identifica conflito entre filmes;

      3.2 - Sistema informa erro ao administrador;

      3.3 - Administrador ajusta o filme.

- <ins>FS3 - Conflito de sala</ins>

      3.1 - Sistema identifica conflito entre salas;

      3.2 - Sistema informa erro ao administrador;

      3.3 - Administrador ajusta a sala.

**📌 UC_08 – Gerar Relatório**

- **Atores:** Administrador 

- **Descrição:** Permitir a geração e envio dos relatórios, que são feitos pelo administrador, para a ANCINE.

**Fluxo Principal**

      1 - Administrador consolida informações por sessão:

          1.1 Quantidade de ingressos por categoria (Normal, Gratuito, Meia-Entrada e Fidelidade);
          1.2 Renda total obtida.

      2 - Administrador envia o relatório por e-mail;

      3 - Administrador envia o relatório para a ANCINE.

**Fluxo Secundário**

- <ins>FS1 - Falha na geração</ins>

      1.1 - Relatório sofre erro na consolidação;

      1.2 - Sistema informa a falha;

      1.3 - Administrador tenta corrige o relatório.

- <ins>FS2 - Falha no envio</ins>

      2.1 - Relatório sofre erro de processamento de envio;

      2.2 - Sistema informa a falha;

      2.3 - Administrador reenvia o relatório.

