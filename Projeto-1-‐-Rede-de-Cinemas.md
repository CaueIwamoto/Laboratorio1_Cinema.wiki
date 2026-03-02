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

- ANCINE acessa o sistema
- ANCINE envia lista oficial de filmes
- Sistema valida os dados recebidos
- Sistema armazena a lista
- Sistema confirma recebimento

**Fluxos Secundários:**

- Lista inválida
- Sistema identifica inconsistência
- Sistema notifica ANCINE
- Processo é encerrado

### 📌 UC_02 – Receber relatório por e-mail (ANCINE)

- Identificação: UC_02
- Descrição breve: Permitir que a ANCINE receba relatórios enviados pelo sistema.

**Fluxo Principal:**

- Sistema gera relatório
- Sistema envia relatório por e-mail
- ANCINE recebe o e-mail

**Fluxos Secundários:**

- Falha no envio
- Sistema registra erro
- Sistema tenta reenviar

### 📌 UC_03 – Receber lista oficial de filmes (Administrador IA)

- Identificação: UC_03
- Descrição breve: Permitir que o administrador visualize a lista oficial enviada pela ANCINE.

**Fluxo Principal:**

- Sistema recebe lista da ANCINE
- Sistema disponibiliza lista ao administrador
- Administrador visualiza lista

### 📌 UC_04 – Gerar relatórios

- Identificação: UC_04
- Descrição breve: Permitir que o administrador gere relatórios do sistema.

**Fluxo Principal:**

- Administrador acessa funcionalidade
- Administrador seleciona filtros/período
- Sistema gera relatório
- Sistema executa <<include>> UC_05 – Enviar relatório por e-mail

**Fluxos Secundários:**

- Não há dados
- Sistema informa ausência de dados
- Processo é encerrado

### 📌 UC_05 – Enviar relatório por e-mail

- Identificação: UC_05
- Descrição breve: Enviar relatório gerado para a ANCINE via e-mail.

**Fluxo Principal:**

- Sistema recebe relatório gerado
- Sistema identifica destinatário
- Sistema formata e-mail
- Sistema anexa relatório
- Sistema envia e-mail
- Sistema registra envio

**Fluxos Secundários:**

- Servidor indisponível
- Sistema registra erro
- Sistema tenta reenviar

### 📌 UC_06 – Cadastrar filmes

- Identificação: UC_06
- Descrição breve: Permitir que o administrador cadastre filmes no sistema.

**Fluxo Principal:**

- Administrador acessa cadastro
- Administrador informa dados do filme
- Sistema valida dados
- Sistema salva filme
- Sistema confirma cadastro

**Fluxos Secundários:**

- Dados inválidos
- Sistema informa erro
- Administrador corrige dados

### 📌 UC_07 – Gerenciar sessões

- Identificação: UC_07
- Descrição breve: Permitir que o administrador crie, altere ou exclua sessões.

**Fluxo Principal:**

- Administrador acessa sessões
- Administrador cria/edita/remove sessão
- Sistema valida disponibilidade
- Sistema salva alterações

**Fluxos Secundários:**

- Conflito de horário
- Sistema informa conflito
- Operação é cancelada

### 📌 UC_08 – Reservar assento

- Identificação: UC_08
- Descrição breve: Permitir que cliente reserve um assento em uma sessão.

**Fluxo Principal:**

- Cliente seleciona sessão
- Cliente escolhe assento
- Sistema verifica disponibilidade
- Sistema reserva assento
- Sistema confirma reserva

**Fluxos Secundários:**

- Assento indisponível
- Sistema informa indisponibilidade
- Cliente escolhe outro assento

### 📌 UC_09 – Validar data de compra

- Identificação: UC_09
- Descrição breve: Validar se a data permite realizar reserva.

**Fluxo Principal:**

- Sistema recebe data
- Sistema verifica regras de negócio
- Sistema confirma validade

**Fluxos Secundários:**

- Data inválida
- Sistema bloqueia operação
- Sistema informa erro

### 📌 UC_10 – Validar fidelidade

- Identificação: UC_10
- Descrição breve: Validar situação do cliente no programa de fidelidade via API.

**Fluxo Principal:**

- Sistema envia dados à API Fidelidade
- API valida cliente
- API retorna status
- Sistema processa resposta

**Fluxos Secundários:**

- API indisponível
- Sistema registra erro
- Sistema informa indisponibilidade

### 📌 UC_11 – Validar mês de aniversário

- Identificação: UC_11
- Descrição breve: Verificar se cliente está no mês de aniversário.

**Fluxo Principal:**

- Sistema consulta data de nascimento
- Sistema compara com mês atual
- Sistema confirma elegibilidade

**Fluxos Secundários:**

- Não é mês de aniversário
- Sistema nega benefício

### 📌 UC_12 – Adquirir ingresso gratuito

- Identificação: UC_12
- Descrição breve: Permitir que cliente fidelidade adquira ingresso gratuito.

**Fluxo Principal:**

- Cliente solicita ingresso gratuito
- Sistema executa <<include>> UC_11 – Validar mês de aniversário
- Sistema confirma elegibilidade
- Sistema emite ingresso

**Fluxos Secundários:**

- Cliente não elegível
- Sistema informa impossibilidade

### 📌 UC_13 – Logar

- Identificação: UC_13
- Descrição breve: Permitir autenticação do cliente.

**Fluxo Principal:**

- Cliente informa login e senha
- Sistema valida credenciais
- Sistema concede acesso

**Fluxos Secundários:**

- Credenciais inválidas
- Sistema informa erro
- Cliente tenta novamente

### 📌 UC_14 – Consultar catálogo de filmes

- Identificação: UC_14
- Descrição breve: Permitir que cliente visualize o catálogo disponível.

**Fluxo Principal:**

- Cliente acessa catálogo
- Sistema exibe lista de filmes
- Cliente visualiza detalhes

### 📌 UC_15 – Reservar sessões

- Identificação: UC_15
- Descrição breve: Permitir que cliente reserve sessão após consulta.

**Fluxo Principal:**

- Cliente consulta catálogo
- Cliente seleciona sessão
- Sistema executa <<extend>> UC_08 – Reservar assento
- Sistema confirma reserva

### 📌 UC_16 – Comprar ingresso

- Identificação: UC_16
- Descrição breve: Permitir que cliente compre ingresso.

**Fluxo Principal:**

- Cliente seleciona sessão
- Cliente escolhe assento
- Cliente realiza pagamento
- Sistema confirma pagamento
- Sistema emite ingresso

**Fluxos Secundários:**

- Pagamento recusado
- Sistema informa falha
- Cliente tenta outro meio

### 📌 UC_17 – Cadastrar (Cliente)

- Identificação: UC_17
- Descrição breve: Permitir cadastro de novo cliente.

**Fluxo Principal:**

- Cliente acessa cadastro
- Cliente informa dados
- Sistema valida informações
- Sistema cria conta
- Sistema confirma cadastro

**Fluxos Secundários:**

- E-mail já cadastrado
- Sistema informa erro
- Cliente corrige dados

---

# Diagrama de Classes

[Link para acessar diagrama de classes pelo draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama_de_Classe&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22CVxMosBQoe5rNpcL4JN9%22%3E7Zxdb%2BI4FIZ%2FDdLuSlQkIYFeFtpOd6ezqoZKM92blZuY4KmJkWMK9NfvMXEIAdOGEHemK0uVGp%2FYJjnn8dcbJy1vOF1%2B4mg2%2BcIiTFtuJ1q2vMuW6zp%2Bvwf%2FpGWVWYLzIDPEnEQqU2EYkResjB1lnZMIp6WMgjEqyKxsDFmS4FCUbIhztihnGzNa%2FtUZivGeYRQium%2F9RiIxyax9t1fYbzCJJ%2FkvO8F5dmaK8szqTtIJithiy%2BRdtbwhZ0xkR9PlEFPpvNwvWbnrA2c3F8ZxIqoU%2BKtzh5eDca%2F3OLiZ%2FPj%2BkJ7f%2FNPW1KJMqVjlPkgXZEpRAqnBmCVipM44kEaUxAkch1AcczA8Yy4IuO9CnRBsBtZwQmh0i1ZsLn8kFSh8ylODCePkBapFVNUJp7lQJLhBKcdIlgRzB6wcp5DnLr9yZ8f0BS1LGW9RKpQhZJSiWUoeN7cxRTwmyYAJwaYq02JCBB7NUCjzLABueSFiml9k5qRnROfKSX8mMfxQytQJcANebjlUxeQTZlMs%2BAqyTLaxCbpZuUXBmBMocFQ1nkqqhrRpIUgRHm%2BqLiCAA8XBEUz4%2B0y8xs4WKHDLYh1Azp7wkFEGRFwmLCOHULpjyuGheCwOopNCCEgS367zXHYLy1flPmliUHZM161rQqIIJzLsTCCBshjLgM4YScTaV%2F4A%2FsB7w86Z3%2FLhwoeQdoo0%2FMnsXAxZAveCyNoNGABaYAnR0WyAu%2BtQ4QaHoViVszQOgde1FDRMARwyfk0S6OgM0eC7hmgILAwNw4DSFFxZb7SoQEKvfzoJvSuEPlPn6bpN%2F36JnV4vuh%2B33dokULKOcEZCPpdyamEwhYBSXMT9XmJx2Xb22PD22fA0HFD0iOkdS4kgTNbPs7w7fLyFQJlxkkwwJ0IX%2B1pB778Zc6fTNdT87VjQdPOPMUc8nzL%2B9nvLDaisJiLPcBhn1GSmR75rgRCW8pnpQRyngcFE24VYmpqmSYMPnCUR4kM2nXFUAPZO7HgNDD%2Fev99uk%2FBL4N4HT5%2BfxndX7e6sna%2B7cbS3bN9fwbI5D%2FErgPX2AJPV5stbiM%2BExQyma1eFFaI%2BTyIcqZgXeW7ZegyS4fmBhVip9SuawxhfCh5eEvFdFj9zfZV8ULXJ48vldmKVJxJwXlbKz5MP2%2BeKYutUUS66kCJI0SbAck2kz9fn10vtPEdE0JQl0f2EJPkplXV3Ve4EG3jAGuM3W%2FE%2BURxTJMhzOYg6XNZF4RLRaiuDamtFzXfSUKyV3b5XBtLf0UZ28jtO57X8cJBdQQHu5lbqj6q9w%2BRa7eWo%2Fm8Eoyiqqbycdw53ZzlN3TJN5qSXfsWhcb%2FnskPj%2F0Z6capOkCwFVSmI4EJuGEemWDAmvJxbFBpGIUXUGAZNqC76LsGzHDTMwYzjkA1Qio0tgozJMfn0owYNVoQzLcJ5puaGuR5j%2B4DG%2BoAQ6plTWPJcknTGEvJIpGgSYamX%2FMLKiB4PjRBi8ThVpMVJSBDP15cdg2AEDYwWeslMVdyIZOb5e%2FS8q2b28yWzVjXZq6enwqzs5e9C9Ybs5bmvymRmZC9Ps7%2FE6l61dC%2FAclpv%2Fur0X%2BmSVDXd%2Fu6OI1OrXK%2Fq%2FgJN92MHLz0bbeX0C%2FlfNvo645b75rhlbgOSRh63TJzOhCBiTlnGxUhwuAFTU5quqamuV1Umt2gchUaME8zfBY2eKWnEqyqYWjSOQiOacxQiduJwUkU0MyWfdKuKZhoyrGpmWjUzNo3oVpVFbIdwxHYjsHVCFCFZHTeplhnb0VhVTLVYHIkFjogwykTQwAihF8rU3OFYoUxb2UfUydyfIZSduj%2FspJBbKaopKWpIifRBvVbvvC1GueVewG9iC5YWCY0UVbGB23HhwFO22djUYNDEtFEbXc0y0lJwEgUJqylVv9P2K214dTstLAcncYCniBh7AbKJDVh6EDRTQQvCSSCMCTbGQSN7r7Tx1TyVqMiBFZE%2BwtYrbTA1zxts4z%2Bp8VMWmxWOjA0Emp24loXT1gfvICQa212le1nD8nDirkz5zmrp7WhDVJybGjAcKyw1JSx9lUIgXKi5Dyu5%2Fs5q0tjk0akqLjm2t6jKhyAzY19RMSYvOVX1JQtC9Rd6YLnBImMsGNOY3Koak2XhmBc7BJ6bg8GczlRVX9DAYAWGj%2FCBJX00qyoMtg847hNLm9mjwVVEE9vi9SNDVdHZUlH98UPyTBC%2Fkg8hPqL85FZaWKrgb%2FlB56Zj2Ti4Ft2MFuUNLHu%2Bd87O%2Fqjl8lzY3XL57sdxdz%2Fg0zfWKDVruI8TAUPu9%2F33cr%2BnmS1%2FGPd3zDWAXf57pqQtr9Inw3%2FRAJjif7NtPX%2F1pYayCMniY%2FDZy5bFJ%2FW9q%2F8A%3C%2Fdiagram%3E%3C%2Fmxfile%3E)


