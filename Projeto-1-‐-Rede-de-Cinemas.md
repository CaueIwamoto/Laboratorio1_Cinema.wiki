# Diagrama de Casos de Uso




[Link para acessar diagrama pelo draw.io](https://drive.google.com/file/d/1yvHn1hWWloiNmeNMKU6v1ZEWLzeKkPtk/view?usp=sharing)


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
