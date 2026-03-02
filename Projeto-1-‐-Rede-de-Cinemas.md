# Diagrama de Casos de Uso




[Link para acessar diagrama de casos de uso pelo draw.io](https://drive.google.com/file/d/1yvHn1hWWloiNmeNMKU6v1ZEWLzeKkPtk/view?usp=sharing)


**Imagem diagrama dos casos de uso:**

<img width="797" height="1790" alt="diagrama_caso_de_uso drawio" src="https://github.com/user-attachments/assets/5aee970e-0b06-46f1-b5d7-c1f96110cd4f" />


## Descrição dos Casos de Uso

**👥 Atores**
- ANCINE
- Administrador IA
- Cliente
- Cliente Fidelidade
- API Programa Fidelidade


### 📌 UC_01 – Enviar lista oficial de filmes

- Identificação: UC_01
- Descrição breve: Permitir que a ANCINE envie a lista oficial de filmes ao sistema.

**Fluxo Principal:**

1 - ANCINE acessa o sistema;

2 - ANCINE envia lista oficial de filmes;

3 - Sistema valida os dados recebidos;

4 - Sistema armazena a lista;

5 - Sistema confirma recebimento;


**Fluxos Secundários:**

2.1 - Lista inválida;

3.1 - Sistema identifica inconsistência;

2.2 - Sistema notifica ANCINE;

5.1 - Processo é encerrado;


### 📌 UC_02 – Receber relatório por e-mail (ANCINE)

- Identificação: UC_02
- Descrição breve: Permitir que a ANCINE receba relatórios enviados pelo sistema.

**Fluxo Principal:**

1 - Sistema gera relatório;

2 - Sistema envia relatório por e-mail;

3 - ANCINE recebe o e-mail;


**Fluxos Secundários:**

2.1 - Falha no envio;

2.2 - Sistema registra erro;

2.3 - Sistema tenta reenviar;


### 📌 UC_03 – Receber lista oficial de filmes (Administrador IA)

- Identificação: UC_03
- Descrição breve: Permitir que o administrador visualize a lista oficial enviada pela ANCINE.

**Fluxo Principal:**

1 - Sistema recebe lista da ANCINE;

2 - Sistema disponibiliza lista ao administrador;

3 - Administrador visualiza lista;


### 📌 UC_04 – Gerar relatórios

- Identificação: UC_04
- Descrição breve: Permitir que o administrador gere relatórios do sistema.

**Fluxo Principal:**

1 - Administrador acessa funcionalidade;

2 - Administrador seleciona filtros/período;

3 - Sistema gera relatório;

4 - Sistema executa <<include>> UC_05 – Enviar relatório por e-mail;


**Fluxos Secundários:**

1.1 - Não há dados;

1.2 - Sistema informa ausência de dados;

4.1 - Processo é encerrado;


### 📌 UC_05 – Enviar relatório por e-mail

- Identificação: UC_05
- Descrição breve: Enviar relatório gerado para a ANCINE via e-mail.

**Fluxo Principal:**

1 - Sistema recebe relatório gerado;

2 - Sistema identifica destinatário;

3 - Sistema formata e-mail;

4 - Sistema anexa relatório;

5 - Sistema envia e-mail;

6 - Sistema registra envio;


**Fluxos Secundários:**

1.1 - Servidor indisponível;

1.2 - Sistema registra erro;

1.3 - Sistema tenta reenviar;


### 📌 UC_06 – Cadastrar filmes

- Identificação: UC_06
- Descrição breve: Permitir que o administrador cadastre filmes no sistema.

**Fluxo Principal:**

1 - Administrador acessa cadastro;

2 - Administrador informa dados do filme;

3 - Sistema valida dados;

4 - Sistema salva filme;

5 - Sistema confirma cadastro;


**Fluxos Secundários:**

1.1 - Dados inválidos;

3.1 - Sistema informa erro;

3.2 - Administrador corrige dados;


### 📌 UC_07 – Gerenciar sessões

- Identificação: UC_07
- Descrição breve: Permitir que o administrador crie, altere ou exclua sessões.

**Fluxo Principal:**

1 - Administrador acessa sessões;

2 - Administrador cria/edita/remove sessão;

3 - Sistema valida disponibilidade;

4 - Sistema salva alterações;


**Fluxos Secundários:**

2.1 - Conflito de horário;

3.1 - Sistema informa conflito;

3.2 - Operação é cancelada;


### 📌 UC_08 – Reservar assento

- Identificação: UC_08
- Descrição breve: Permitir que cliente reserve um assento em uma sessão.

**Fluxo Principal:**

1 - Cliente seleciona sessão;

2 - Cliente escolhe assento;

3 - Sistema verifica disponibilidade;

4 - Sistema reserva assento;

5 - Sistema confirma reserva;


**Fluxos Secundários:**

3.1 - Assento indisponível;

3.2 - Sistema informa indisponibilidade;

2.1 - Cliente escolhe outro assento;


### 📌 UC_09 – Validar data de compra

- Identificação: UC_09
- Descrição breve: Validar se a data permite realizar reserva.

**Fluxo Principal:**

1 - Sistema recebe data;

2 - Sistema verifica regras de negócio;

3 - Sistema confirma validade;


**Fluxos Secundários:**

3.1 - Data inválida;

3.2 - Sistema bloqueia operação;

3.3 - Sistema informa erro;


### 📌 UC_10 – Validar fidelidade

- Identificação: UC_10
- Descrição breve: Validar situação do cliente no programa de fidelidade via API.

**Fluxo Principal:**

1 - Sistema envia dados à API Fidelidade;

2 - API valida cliente;

3 - API retorna status;

4 - Sistema processa resposta;


**Fluxos Secundários:**

1.1 - API indisponível;

1.2 - Sistema registra erro;

1.3 - Sistema informa indisponibilidade;


### 📌 UC_11 – Validar mês de aniversário

- Identificação: UC_11
- Descrição breve: Verificar se cliente está no mês de aniversário.

**Fluxo Principal:**

1 - Sistema consulta data de nascimento;

2 - Sistema compara com mês atual;

3 - Sistema confirma elegibilidade;


**Fluxos Secundários:**

1.1 - Não é mês de aniversário;

1.2 - Sistema nega benefício;


### 📌 UC_12 – Adquirir ingresso gratuito

- Identificação: UC_12
- Descrição breve: Permitir que cliente fidelidade adquira ingresso gratuito.

**Fluxo Principal:**

1 - Cliente solicita ingresso gratuito;

2 - Sistema executa <<include>> UC_11 – Validar mês de aniversário;

3 - Sistema confirma elegibilidade;

4 - Sistema emite ingresso;


**Fluxos Secundários:**

2.1 - Cliente não elegível;

2.2 - Sistema informa impossibilidade;


### 📌 UC_13 – Logar

- Identificação: UC_13
- Descrição breve: Permitir autenticação do cliente.

**Fluxo Principal:**

1 - Cliente informa login e senha;

2 - Sistema valida credenciais;

3 - Sistema concede acesso;


**Fluxos Secundários:**

1.1 - Credenciais inválidas;

2.1 - Sistema informa erro;

1.2 - Cliente tenta novamente;


### 📌 UC_14 – Consultar catálogo de filmes

- Identificação: UC_14
- Descrição breve: Permitir que cliente visualize o catálogo disponível.

**Fluxo Principal:**

1 - Cliente acessa catálogo;

2 - Sistema exibe lista de filmes;

3 - Cliente visualiza detalhes;


### 📌 UC_15 – Reservar sessões

- Identificação: UC_15
- Descrição breve: Permitir que cliente reserve sessão após consulta.

**Fluxo Principal:**

1 - Cliente consulta catálogo;

2 - Cliente seleciona sessão;

3 - Sistema executa <<extend>> UC_08 – Reservar assento;

4 - Sistema confirma reserva;


### 📌 UC_16 – Comprar ingresso

- Identificação: UC_16
- Descrição breve: Permitir que cliente compre ingresso.

**Fluxo Principal:**

1 - Cliente seleciona sessão;

2 - Cliente escolhe assento;

3 - Cliente realiza pagamento;

4 - Sistema confirma pagamento;

5 - Sistema emite ingresso;


**Fluxos Secundários:**

3.1 - Pagamento recusado;

4.1 - Sistema informa falha;

3.2 - Cliente tenta outro meio;


### 📌 UC_17 – Cadastrar (Cliente)

- Identificação: UC_17
- Descrição breve: Permitir cadastro de novo cliente.

**Fluxo Principal:**

1 - Cliente acessa cadastro;

2 - Cliente informa dados;

3 - Sistema valida informações;

4 - Sistema cria conta;

5 - Sistema confirma cadastro;


**Fluxos Secundários:**

3.1 - Sistema informa que e-mail já está cadastrado;

3.2 - Sistema informa erro;

2.1 - Cliente corrige dados;


---

# Diagrama de Classes

[Link para acessar diagrama de classes pelo draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama_de_Classe&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22CVxMosBQoe5rNpcL4JN9%22%3E7Zxdb%2BI4FIZ%2FDdLuSlQkIYFeFtpOd6ezqoZKM92blZuY4KmJkWMK9NfvMXEIAdOGEHemK0uVGp%2FYJjnn8dcbJy1vOF1%2B4mg2%2BcIiTFtuJ1q2vMuW6zp%2Bvwf%2FpGWVWYLzIDPEnEQqU2EYkResjB1lnZMIp6WMgjEqyKxsDFmS4FCUbIhztihnGzNa%2FtUZivGeYRQium%2F9RiIxyax9t1fYbzCJJ%2FkvO8F5dmaK8szqTtIJithiy%2BRdtbwhZ0xkR9PlEFPpvNwvWbnrA2c3F8ZxIqoU%2BKtzh5eDca%2F3OLiZ%2FPj%2BkJ7f%2FNPW1KJMqVjlPkgXZEpRAqnBmCVipM44kEaUxAkch1AcczA8Yy4IuO9CnRBsBtZwQmh0i1ZsLn8kFSh8ylODCePkBapFVNUJp7lQJLhBKcdIlgRzB6wcp5DnLr9yZ8f0BS1LGW9RKpQhZJSiWUoeN7cxRTwmyYAJwaYq02JCBB7NUCjzLABueSFiml9k5qRnROfKSX8mMfxQytQJcANebjlUxeQTZlMs%2BAqyTLaxCbpZuUXBmBMocFQ1nkqqhrRpIUgRHm%2BqLiCAA8XBEUz4%2B0y8xs4WKHDLYh1Azp7wkFEGRFwmLCOHULpjyuGheCwOopNCCEgS367zXHYLy1flPmliUHZM161rQqIIJzLsTCCBshjLgM4YScTaV%2F4A%2FsB7w86Z3%2FLhwoeQdoo0%2FMnsXAxZAveCyNoNGABaYAnR0WyAu%2BtQ4QaHoViVszQOgde1FDRMARwyfk0S6OgM0eC7hmgILAwNw4DSFFxZb7SoQEKvfzoJvSuEPlPn6bpN%2F36JnV4vuh%2B33dokULKOcEZCPpdyamEwhYBSXMT9XmJx2Xb22PD22fA0HFD0iOkdS4kgTNbPs7w7fLyFQJlxkkwwJ0IX%2B1pB778Zc6fTNdT87VjQdPOPMUc8nzL%2B9nvLDaisJiLPcBhn1GSmR75rgRCW8pnpQRyngcFE24VYmpqmSYMPnCUR4kM2nXFUAPZO7HgNDD%2Fev99uk%2FBL4N4HT5%2BfxndX7e6sna%2B7cbS3bN9fwbI5D%2FErgPX2AJPV5stbiM%2BExQyma1eFFaI%2BTyIcqZgXeW7ZegyS4fmBhVip9SuawxhfCh5eEvFdFj9zfZV8ULXJ48vldmKVJxJwXlbKz5MP2%2BeKYutUUS66kCJI0SbAck2kz9fn10vtPEdE0JQl0f2EJPkplXV3Ve4EG3jAGuM3W%2FE%2BURxTJMhzOYg6XNZF4RLRaiuDamtFzXfSUKyV3b5XBtLf0UZ28jtO57X8cJBdQQHu5lbqj6q9w%2BRa7eWo%2Fm8Eoyiqqbycdw53ZzlN3TJN5qSXfsWhcb%2FnskPj%2F0Z6capOkCwFVSmI4EJuGEemWDAmvJxbFBpGIUXUGAZNqC76LsGzHDTMwYzjkA1Qio0tgozJMfn0owYNVoQzLcJ5puaGuR5j%2B4DG%2BoAQ6plTWPJcknTGEvJIpGgSYamX%2FMLKiB4PjRBi8ThVpMVJSBDP15cdg2AEDYwWeslMVdyIZOb5e%2FS8q2b28yWzVjXZq6enwqzs5e9C9Ybs5bmvymRmZC9Ps7%2FE6l61dC%2FAclpv%2Fur0X%2BmSVDXd%2Fu6OI1OrXK%2Fq%2FgJN92MHLz0bbeX0C%2FlfNvo645b75rhlbgOSRh63TJzOhCBiTlnGxUhwuAFTU5quqamuV1Umt2gchUaME8zfBY2eKWnEqyqYWjSOQiOacxQiduJwUkU0MyWfdKuKZhoyrGpmWjUzNo3oVpVFbIdwxHYjsHVCFCFZHTeplhnb0VhVTLVYHIkFjogwykTQwAihF8rU3OFYoUxb2UfUydyfIZSduj%2FspJBbKaopKWpIifRBvVbvvC1GueVewG9iC5YWCY0UVbGB23HhwFO22djUYNDEtFEbXc0y0lJwEgUJqylVv9P2K214dTstLAcncYCniBh7AbKJDVh6EDRTQQvCSSCMCTbGQSN7r7Tx1TyVqMiBFZE%2BwtYrbTA1zxts4z%2Bp8VMWmxWOjA0Emp24loXT1gfvICQa212le1nD8nDirkz5zmrp7WhDVJybGjAcKyw1JSx9lUIgXKi5Dyu5%2Fs5q0tjk0akqLjm2t6jKhyAzY19RMSYvOVX1JQtC9Rd6YLnBImMsGNOY3Koak2XhmBc7BJ6bg8GczlRVX9DAYAWGj%2FCBJX00qyoMtg847hNLm9mjwVVEE9vi9SNDVdHZUlH98UPyTBC%2Fkg8hPqL85FZaWKrgb%2FlB56Zj2Ti4Ft2MFuUNLHu%2Bd87O%2Fqjl8lzY3XL57sdxdz%2Fg0zfWKDVruI8TAUPu9%2F33cr%2BnmS1%2FGPd3zDWAXf57pqQtr9Inw3%2FRAJjif7NtPX%2F1pYayCMniY%2FDZy5bFJ%2FW9q%2F8A%3C%2Fdiagram%3E%3C%2Fmxfile%3E)
