# Diagrama de Casos de Uso


[Link para acessar diagrama de casos de uso pelo draw.io](https://drive.google.com/file/d/1yvHn1hWWloiNmeNMKU6v1ZEWLzeKkPtk/view?usp=sharing)


**Imagem diagrama dos casos de uso:**

<img width="1425" height="996" alt="Caso_de_uso_2 drawio (1)" src="https://github.com/user-attachments/assets/d69b58f6-c91d-422c-8ddc-79219e22bf64" />


## Descrição dos Casos de Uso

**👥 Atores**
- ANCINE;
- Administrador IA;
- Cliente;
- Cliente Fidelidade;
- API Programa Fidelidade;


### UC_01 – Criar Conta

Identificação: UC_01
Descrição breve: Permitir que um cliente crie uma conta no sistema.

Fluxo Principal

Cliente acessa a opção Criar Conta

Cliente informa seus dados pessoais

Sistema valida os dados informados

Sistema registra a conta do cliente

Sistema confirma criação da conta

Fluxo Secundário

FS001 – Criar Conta Fidelidade

Cliente solicita criação de conta fidelidade

Sistema redireciona para o caso de uso Criar Conta Fidelidade

UC_02 – Criar Conta Fidelidade

Identificação: UC_02
Descrição breve: Permitir que um cliente crie uma conta no programa de fidelidade.

Fluxo Principal

Cliente seleciona criar conta fidelidade

Sistema verifica se o cliente possui conta

Sistema registra conta fidelidade

Sistema habilita benefícios do programa fidelidade

Fluxo Secundário

FS001 – Reservar Assento Especial

Cliente solicita reserva de assento especial

Sistema registra preferência de assento especial

FS002 – Obter Ingresso Gratuito

Sistema verifica pontos acumulados

Sistema concede ingresso gratuito ao cliente

UC_03 – Entrar na Conta

Identificação: UC_03
Descrição breve: Permitir que o cliente acesse sua conta no sistema.

Fluxo Principal

Cliente seleciona entrar na conta

Cliente informa login e senha

Sistema valida as credenciais

Sistema concede acesso ao sistema

Sistema executa Analisar Benefício de Meia-Entrada [FS001]

Fluxo Secundário

FS001 – Analisar Benefício de Meia-Entrada

Sistema verifica se o cliente possui direito à meia-entrada

Sistema registra benefício na conta

UC_04 – Analisar Benefício de Meia-Entrada

Identificação: UC_04
Descrição breve: Verificar se o cliente possui direito ao benefício de meia-entrada.

Fluxo Principal

Sistema verifica dados do cliente

Sistema valida documentação ou condição

Sistema registra benefício de meia-entrada

UC_05 – Consultar Catálogo de Filmes

Identificação: UC_05
Descrição breve: Permitir que o cliente visualize os filmes disponíveis.

Fluxo Principal

Cliente acessa catálogo de filmes

Sistema apresenta lista de filmes disponíveis

Cliente seleciona filme para visualizar detalhes

UC_06 – Comprar Ingresso

Identificação: UC_06
Descrição breve: Permitir que o cliente compre um ingresso para uma sessão.

Fluxo Principal

Cliente seleciona filme desejado

Sistema executa Reservar Sessão [FS001]

Cliente seleciona assento

Sistema executa Reservar Assento [FS002]

Sistema executa Conceder Meia-Entrada [FS003]

Sistema confirma compra do ingresso

Sistema gera ingresso

Fluxos Secundários

FS001 – Reservar Sessão

Sistema registra sessão escolhida

FS002 – Reservar Assento

Sistema verifica disponibilidade do assento

Sistema reserva assento escolhido

FS003 – Conceder Meia-Entrada

Sistema verifica se cliente possui benefício

Sistema aplica desconto no ingresso

UC_07 – Comprar Ingresso Digital

Identificação: UC_07
Descrição breve: Permitir que o cliente receba o ingresso em formato digital.

Fluxo Principal

Cliente seleciona opção de ingresso digital

Sistema gera ingresso eletrônico

Sistema disponibiliza ingresso no aplicativo ou e-mail

UC_08 – Comprar Ingresso Impresso

Identificação: UC_08
Descrição breve: Permitir que o cliente obtenha o ingresso impresso.

Fluxo Principal

Cliente seleciona ingresso impresso

Sistema envia pedido de impressão

Sistema entrega ingresso físico ao cliente

UC_09 – Reservar Assento

Identificação: UC_09
Descrição breve: Permitir que o cliente escolha um assento para a sessão.

Fluxo Principal

Sistema apresenta mapa de assentos

Cliente seleciona assento

Sistema registra reserva do assento

Fluxo Secundário

FS001 – Rejeitar Reserva Duplicada

Sistema detecta assento já reservado

Sistema rejeita reserva

Cliente seleciona outro assento

UC_10 – Reservar Sessão

Identificação: UC_10
Descrição breve: Permitir que o cliente selecione uma sessão para o filme.

Fluxo Principal

Sistema apresenta sessões disponíveis

Cliente seleciona sessão

Sistema registra reserva da sessão

UC_11 – Conceder Meia-Entrada

Identificação: UC_11
Descrição breve: Aplicar desconto de meia-entrada para clientes elegíveis.

Fluxo Principal

Sistema verifica benefício do cliente

Sistema calcula valor com desconto

Sistema atualiza valor final do ingresso

UC_12 – Rejeitar Reserva Duplicada

Identificação: UC_12
Descrição breve: Impedir que um mesmo assento seja reservado mais de uma vez.

Fluxo Principal

Sistema verifica reservas existentes

Sistema identifica duplicidade

Sistema bloqueia nova reserva

UC_13 – Gerenciar Sessões

Identificação: UC_13
Descrição breve: Permitir que o administrador gerencie sessões de filmes.

Fluxo Principal

Administrador acessa gerenciamento de sessões

Administrador visualiza sessões existentes

Administrador altera ou remove sessões

Sistema salva alterações

UC_14 – Cadastrar Sessões

Identificação: UC_14
Descrição breve: Permitir que o administrador cadastre novas sessões.

Fluxo Principal

Administrador acessa cadastro de sessões

Administrador informa dados da sessão

Sistema registra sessão

Sistema confirma cadastro

UC_15 – Gerar Relatórios

Identificação: UC_15
Descrição breve: Permitir que o administrador gere relatórios operacionais.

Fluxo Principal

Administrador solicita relatório

Sistema coleta dados

Sistema gera relatório

Sistema apresenta relatório

UC_16 – Selecionar Lista de Filmes

Identificação: UC_16
Descrição breve: Permitir que o administrador selecione os filmes disponíveis.

Fluxo Principal

Sistema recebe lista oficial da ANCINE

Sistema executa Gerar Lista Oficial de Filmes [FS001]

Administrador seleciona filmes desejados

Sistema executa Disponibilizar Lista de Filmes Selecionados [FS002]

Fluxos Secundários

FS001 – Gerar Lista Oficial de Filmes

ANCINE envia lista oficial

Sistema registra lista no sistema

FS002 – Disponibilizar Lista de Filmes Selecionados

Sistema publica filmes selecionados para os clientes

UC_17 – Gerar Lista Oficial de Filmes

Identificação: UC_17
Descrição breve: Permitir que a ANCINE forneça a lista oficial de filmes.

Fluxo Principal

ANCINE envia lista de filmes

Sistema recebe dados

Sistema registra lista oficial

UC_18 – Disponibilizar Lista de Filmes Selecionados

Identificação: UC_18
Descrição breve: Disponibilizar aos clientes os filmes selecionados.

Fluxo Principal

Sistema recebe lista selecionada

Sistema publica lista no catálogo

Clientes passam a visualizar filmes disponíveis

UC_19 – Reservar Assento Especial

Identificação: UC_19
Descrição breve: Permitir que clientes fidelidade reservem assentos especiais.

Fluxo Principal

Cliente fidelidade seleciona assento especial

Sistema verifica disponibilidade

Sistema confirma reserva

UC_20 – Obter Ingresso Gratuito

Identificação: UC_20
Descrição breve: Permitir que clientes fidelidade obtenham ingressos gratuitos.

Fluxo Principal

Sistema verifica pontos acumulados

Sistema valida elegibilidade

Sistema gera ingresso gratuito

Cliente recebe ingresso