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

https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama_de_Classe&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22CVxMosBQoe5rNpcL4JN9%22%3E7V1pc6PIlv01FfFmIqqDHekj%2ByIQAoQQ%2BjKB2MS%2BS8Cvn8SWq8ouVberyur3ekYO24KbSQJ5z13ykKQ%2BoUw%2BCI1bndTSD7JPCOQPn1D2E4LA%2BIIEH7NkfJYQS%2BJZEDWxf630VWDGU3AVQldpH%2FtB%2B6piV5ZZF1evhV5ZFIHXvZK5TVNeXlcLy%2Bz1WSs3Cr4TmJ6bfS%2B1Y787PUsXCPlVLgZxdHo5M0wsn0ty96Xy9U7ak%2BuXl29EKPcJZZqy7J638oEJsrnzXvrl%2BTj%2BB6VfLqwJiu49B8jQJhjokCSPtHhK9k67FA%2Bfb7RyFbXd%2BNIH7SXOM7cAe3RYFp15LYHBvpvFUQG2PXB40ADBOWi6GHQfdS3oygpIvVOc%2BYo7lv18krZzvfRljz6VTTyBZt3s2iYobrorEhDiVQ1zPhKIISBtghbU2bxcOfxGpLrDq4qK23ZXgVdmmVu18fHLbeRuE8UFXXZdmV8rXU5xF5iV6811LgDc84V0%2BctFPnfS2c36aydJRQRO1JbXAtANwfBNh151IgRlHnTNCKqcvoUNgT0fd%2FmKMZi4AufaDHrdvRrSFwtxrwiPvjT9FQRg44qDn8AE%2Fj0m%2Fgw73wAF3HL3pMCmTAOmzEqACLYon5ETZ9kb0Qt4siDsfgidFqggLiLlqQ6LfZUY1%2B6bRSU4NsyerOsU%2B35QzGovO7dzn3U8K7Qq46J76iucBr%2Bg9xjoD%2FwTDi6cAfvw133wO1dvOqYswL248VM3BABAl2AG0U9jA3T3r6ACIX4MivF1lQ8HAYo9UPDBKACbZcPHBXB0d0IDjtwJDcQDDB8MBrdtQVf%2BWrR4BxLIxe8jgeRcd5XBKf85W08RTJL%2BNvyM%2FDISsvhJw89IeMml4F%2BCQQ4UmgVf9b6dYcF%2Bhr%2FDBvo9NtAbOMjcY5Btyjbu4nJuv3mu%2BwYffwWB1xiPi1PQxN0t3f%2BS0hd%2FqXMYwu5k%2Fo9Y8NHmHwWN27ykjP%2F6r08Ikc3N%2BPEZbEbPqHkWHZu3EqDCV%2FXu40Fg%2BAOCyU0X8kDTR6PpBnxAaey7DVPmVeN%2BBdjfhB30A8IP%2Bj%2B2UngqgWyJdJWGG%2B4zVn1%2BGXcH%2FnfD9u9HsGXfeMGfAIz8DmBzsy%2FDW6CfUxmVIF3jvkqB1vvCD%2Fyrzr%2FWUcqnGDSrJwm6bryOX90exPhXyguGuNvPh%2F%2BB4Ndd59ravM0O3%2B6MLzsF6Lzno%2FCXXefbsq%2BHPe19Pc6nZhLkq00ACR%2FPff5U%2FjTUfqnhx25eFv72FBcvRdeqb0flMPEFPEAaBX9pxd8jqgkyt4vPr5V4Cy5Ph4JLdMdvKlxt7WvLm1nwdayMLNDXgMTfcCNv6sMw9Gf1wcbzFXwF7pdb%2BfWoSv4YuQ%2Fu5af8nwmiqPuLzMsS%2BrE7e0ET9hpN96NeFu8Mjd97rkdo%2FD9DvcDvTZAeKHgvCnxwIWLZuPfCwt2Il%2BUDCh8MhdbN7gaDj2BdbrsE9IGDD8ZB1QReSbttcLdB0N3omJf04xfQ8CDh7k3CoffKDV%2F4mIcP%2BDAf4IF2%2BgwMedi4rcoiPsYzaeIHM1%2FyH8yM3IbHDSLkAY%2FfJWmDwovd5mV8Cd0RGMQHRIvblNm14Q%2BhzFD8O%2FT8rZzZv58y%2B%2FQ%2B2ou8jYr70l74W1D9Be2FIn9Kk92H9kJvzC958F6%2FxHsBWOa%2Flr%2FCiz9xSddmsMXbGUf3GuWi751fcMP9PILXbWx8vnY6NX%2FORv8rcQv5y7h1vwlIN%2BjxByZ%2BHxNd3PVZ%2BYwLs2vADdwrpcHuleqi76XJH9D4KWhEQRE0fws0yHtRI%2Bh7CdMHNH4KGn7fuJ5b%2FmY4eQ9pdi%2F6BHsvaXYDGQ%2FW7N6s2d3SCOy9tMjDIfzEdCMggzzXd%2BfmmnuyZXeb0fheMvUBi5%2BEReDH3V0xQXxAhLhNlF1zh58lym429k%2FkyZB%2FB1H2u%2FPDfkvlDyrqo6goJovnPvg1q4f%2FmoxCXnsB%2FCOmYN2ExA0q6p0G%2FogLP3jKVoX3CgYfkTbe1O6NYeQDBb%2BFgqL8Rar6b5p%2BdVO9t2ZaPHDwWzgIcje%2B2wuQHzEB6zYQbqSCDyD8FhDCOLgbDj5k7tVN%2Fd54KvFOHDxIpH%2FC1KubyrzxvOFh%2FL9l%2FFkZ3Zc4ulsguDET94GF3xsf%2FA1E4t1mV916WeOBh9%2BclTm%2Fs%2Frq7eg7oWJ5r4ABP4iljyKWjJkIBBd6v4WVEPzNaPJuySP8XnIJfniL9%2BKji6u7raJyN3oJfi%2B%2F9ADC%2B1%2FoAcON0r8bFu7GMSHv5ZgeWPiZFzu6oL8fGO7HM72XX7gBhgfB8E9YYOm2Nt%2FLMDx8wM8tsfQle7zjKOIjpsXfjgzvJZ0fqHj%2F44fiHLsNNz%2BE%2BA%2Bnn5r8TBf1wWY9pDPYswa7Hv6%2B9Xqvuv%2BmG2710s9C44dD0S%2FB4vX8lRte%2BXkNqnms%2B%2BqCibovXwo%2Bt08D1HmaKQ5Vw1M7L%2BUvy1ZtXVCa9%2FG8fCLkB2c3cptvFrh6bv83Vrh60eY3Gv6y%2Bu7LuzFvVuPFXpaI%2BXgngPw%2FUjmJXFUOec9XNAub6PgvBMdn3wBAAT9%2FAsF%2F3QTHl3Xz3griF8H8yv%2B8PHfwDWbiG4vsfdfCR2AL%2FR5bb%2BgI4uXVrC90xN2gdYPL%2FiG0fnVNujiP5vYa75Xe5wVZgHbjfF5%2BHeGTKohmnbltMBM28%2B0sE%2FAPoyjdTA%2ByEVE0pVNgD3xSoB0euTAcRaUCfYlEOkol8LliolRhDWfD6heVNVqLNyhboqFYiilfHBbpitVbmXEGeViEyhbq1K2FaklJSGMLWjTYBaZPOq4lHs1EJah8WQvRYiMkXiaOFrqevN%2F7m5WF8BRFcxIl61RGqbQUUQyncyyni6BooCgP3CNFXziaevujSxytOyJ1SZ5rIuD2aQrcKKU7oERnqMtTPXCkxNKUZXAxN9CRt5VS3nAMffQcbidBK%2BOyk%2BPyyE2QaWyd52viKDoFx6mgj7k3p%2BXmdjk6fKrFSMZTLUpiqEh91gh1PeuJYyVDGvQdF6s5P%2FAbcIRLURdwffM9qgbFLihYpVeUQa%2BYfKx5SqqEE8kMKI2bURTwGzM2uN26qUaKInZnKLCm0JVGRtjx%2BuUwYfvaLbZeDSllFrbAYPmL5xbcbmdgJ%2BzMzd3CrqK1K5GZBrEpR%2BFWduLwyWaVUYiCw1bVVYfVN7qjW4btm3aQeva0a%2B3SO%2FX4fiXW4zBtXLgbYtq%2FiEfZ161tbMFeWQlmy2LAFV4WmutFTYlmjow49DmiDktuewFn1uysFKuTAK8moqKhdXHJps7gDptz5p1PlJr05chOGBiz4LqtqoXlhL0Tbc8JwDLNb4OWmAFwoXK1dXWc3BaWQeA7UIbs9gRRoaaNtwmN5Wki4eaeEIGR0LV6yT3M5ByRLJVC3RsjD8IgHfo0y%2BRFuV5RpuWsyqnQWwn1JNDFXM5z6wOEavRYqADxWtfX82mXSW2egIrpwC82S%2F6w4cwGMYEr4Im8PBocJhhtZoDyfN10i0ZthpDMgoPoL1eEJoFqioAeVEOSzUOF9nnu9%2BbcLG1tq9CQd%2BwgJIcFG4WclwYuJuRh5NpEgteGA%2FX0ihha1ui1nbyYDODsjQE4n35X1hIKeVOOzUAS%2FNnVeYrVF0FDuLigMa14gW3yaIaZFzpPfaeoB0EUqHWatZWDuW0U4expZLqNhDA9C7Q2VIgZ1wakwBrRpMfjaon762gJSyFMscBL0URPlEU1dQ5nmZaVljmVd6Gp1lgE44oJXzz4sogL2VAEdSIiwg5GfANtlLwXSseNOiGL3SVigtMsIG4zG5ZDnEGz7EUzL%2FgaQE6smxTHSy8qOVLJ4VEtDjKWceP6DO8X4tGNQ420RRG2mb1Wh9buiB%2FEg7dNG0eDbG%2Bw5Un3ePwSlq2ZaQe2mAy9ET1lDDg8PtTeGkKqSIjE6VJYlIdh9JyH8gejBRGF3kBbXmS3nXDY06ssiUYGxhTPUzITIewj7RrJNFrYusuOKTAd97iawLEllHGO60tbxmNH3Ord9dQVosCAzItuKkMIc1BpjHJNtWGrUxR%2BM%2FtuQ%2BZIC0bLXe%2Bfeqr3y8qdZpisE1rb7IFFwopO6WyxgrdtVwdLwuFs0KBT7TsQkuh%2BB128vQKNBG7wMm1k2pYC2oBM4ASBN0to6eJJSaum2JaCm6XkaaQg4OiEgdDMyz49ueZRVGo200mCMIqQOpWKypdDcURNmTztzrnPb4dIPYq1t6hWYpaySGHi3SRdsIMWMm0aV25cFRC04NphNszGMYFp8TBqTeM2ZEFWQou6yKXHQlru9LkPeMP0UX6jDSdQdmjEFNTh94wRykYFJNPZUtMS1%2FAiCUaH9fPCk3nRs9uagifqwpFF5tv0ELYYcSaSMW9IX5XX1na2IxBb6eMqRzpSqW1oL9Zy11SKrMM72hdgfieZsmT3qOOtzlBG1CcZPU7p2t0fFhMZ7lRc8Xda4oL8ibbXND6NSSWVZT8nM6uBxBl0K5C7lsXTuedHvrdduVLTY7I31cIXZDvF2AgLlTN%2BWO4Yc69VIxZFSSEzwc7wHAbSNNGBadUhNmfvVLpbQpYX3gperwsKXiySDl0P87l5t0B0be4q1m03ycbLtxaMGFEBDWM7WzeD0z1Gl8tdLR4O23NcrnpdXLQjXQqhyvq7OJ2RJWZZ5WdQI%2BNuUKipQuGIDiIrTaeLzMOUWLRIfJ%2F1uYRlFO6E%2BN51pa1%2BjpUYtaFuhMhkU9ZTsELy1trKBFLGQIvGKQkOi8CYdYbUKg6No4DpkbpQLgfgfmiV79chZB18sF2tTHjLZ8aaYYbSl6DRkegNtZzt7FAE%2FdklylARAbx1UTqkBw%2FicHyn13Xv1rm%2F3kiEaQzjvtdMq18nrpt4AazlcV2oJSEvIMWPFv1QkJIC4uSJPs6xpTrLYgWRJ1mxyYA6iALKWPGKYAsGWo%2BmHRHnHMHNSRhIX3bVAEE4k6BXA2QpHd2h3qBvh%2FVC1tJ%2BcallWRB2dHJMBq9AL11EtJWxQ7TqUI12YvFJm1dppPSUl%2BnumJTZnJtFiOCgmMCvkZHvrDVbnCqRtngLdAazGybgrLO1vUmO2E7JCtsXWVvK3XElMLtJwLJgmvVWMYkQ05ia6XsN9CJvQs5sRKOxMH1Z8FExRPdmcoKn6Dwk6Go%2F59oKLnoAwbOtubaRmsGxALZIc0NVSZLsucHiOAeFubm2gKEqFsh8Yxpd5fH02Pr8fF58PGGhHm5Mt8Gl%2FYUobULXmxPiwqrHJ5mvLjqXcHph0BD6CV%2BHFrF6R2e76eQejgQhXJaFtTYXHYte0o4WyEKTpZ228oD3bXaQOvtBDVpnsqwYiAdiD3UhvMV607aXZoUELdC5NW3SNOxxMkkzT672pnlOPS8jYxDEeavJzQbzyoOXcmVSaKO4HDBDXdEaZ%2BLC1sMuUUauK6IwJGmF83TlmHom29pJTexR9QZshC8XgzhZwITopTj%2FX53qui64Ily7JrU%2FHOd%2B7t1Iq7RSCY9lYXlQ5O%2B2iQ6MHR%2FDPWSqvjrkZ%2Fm42pQnamgwlB60YfuUYlFsHZzB%2BAahL1NByt1WW0jSYqg2i9VOzsqDgphJaS7RAanINuCoNCR2VYk1Mndhsd0UqZifLDOz2%2BbqEbhXCZd2eQtfSiJX1XqvxWFSjGbHZyB9o80grRV96LtMnXGfYTIX0jv7bIH8hLAtkByUuIGnjnWWFJ8RtdDqfYJiV1VH5EnehCOFNypJLRqJLXBh4at7LK4QojowcEKTma10ZhLq0LIoqS3KcUJhbtYXigFJz%2B58sPcHeC9BWbdCFb%2FrjFk5zooirSZbHGCJKOYkQ%2FVXqE5pVLjeZeJmtHZUJo3xGMv4FoCjEFc6cAQ0MFwc2W9WgkBntDxGrbiFj8CXartC0RqyURdOGh2INeTNPcxYfVgLi7GVVdI5zRJ2nXPiJIULCifXvD6204k49Y3azlE89fbBMWLndJfJlQM8m2Fc4cX8ohrt5InqNcJBBqWdxvGjfApZqzGhfYAZIEZMO19frN2hkpYToXDOce52aWm19aEQF4ieHhYJLg9wBu%2BVsE44u9bS4yINhdCrmxOZj%2FQkunsKZFbYjt8geniollgb9UsJXmi0NSQXHPM2huUvuCVv9XEtaA4ZndC0WxHbJkc11NgdPTfB5NnATcyrwUVtOzYoGcTv46N4yhyVC5dNoCWrVo3ZhUY9VwyIwIq8AanlOaEaCx5vef9wGMcmlk8TJudkVHXbJQTFxhSzycno7aTCemMtmsAa5qAcLAOzRBxR9rZ9QeIY2vvoiRLT1Ebi9dTYVmqMInl%2B9k5exRWV0R1ImSjOXLgVjT1ulfzYizgIFyNcAU0gtrs1gWl7s8oHbwncOgdQNnV07Wp2Xzm1yy%2B85QaMc9qE3SaJiOw2ft9UIr%2BFVJ4LLJM2KNnv%2BXG%2FQxlczJwLB37WqrvWl7DVzlrcFSG8rZv6ULu5X8UkFjkU7OyCmgxtxNWnYU4z%2FQM6181Mv%2BzZ1YIQyQ1IKfG9YnV%2B04nl1g2xc5UKxGKnuFl7oqjZKZw0kBby9cqsy7119vnSH02vNohzK5WYDacGLSBlh0mbvI6xpsoPlVysx723nkpRM9neh4wVpfEOPmLLYofzrB%2BC3CNMd8ZwxjeLM4rZFwjfFwKPO8smMhkIp0XJXvrcPtfAmW17FVoANHMc8c8lCT%2B9QMivWFuQa5fRynjG8tkJ7F7Q6x0sQxsB04ou8dkW9%2FlzQq7AESC0YYxtnwiWpJWhKGLMgjpFI1Z%2BUqIUBvV2vBTsE8weWWvbDmsw%2BNooc7ap7%2FedXJfNnja36yhK6%2F1Z05YxzFLbsDzWZnPuFKttnNwtE%2Bxgs5S0yRLEDAReHF0rnIdaheoj3Jk4CCDNprHdVrJzv4QlVu8yiGwzYY5Mu%2FzYW8QQHxFJu6wEr2PYHqQcisCugMZ9s5%2BDWA6i%2FYphGEFYa%2BezlTV1IxCMArI%2FugwYIT3QG5COXmptdE3GaFNlHMgwkxBpv%2BaLlXqpbBYdtaJa7Wb49vzBDJlpPEGBlzoCkTDkCs8obSvLwWl1DI88z%2BPleS3ELMZ3yK4mN%2BTstxh0XENJa3VGrB2Rpfg8rmJg69InTEuDkRHeaoLKHfa7HJ1WxTL3n1XGk8Iq8JG6LhdGP81JUkFsgRwAvmxkXz1Gpupo85hBZyhhbhU5obFG%2BPoG6sgxry5Ozmprg0al5wYXVGWLbVUh%2BcUUt9G5CAtSpGx%2FbwZaeeZni%2BMEjYemwmjpkVIb4ynIlYlv7pZrhi1PObyGQUil13q7LPbNKl4bx1W9EZWngR6G2sro4fsSjGkSNzsl%2BNR7zQR70sRak8E5kKnNJjKY2PrsTPOwleBkGrNFKjW9Sl8BHUZsHEUWH6WxBRxiTTFzLYa50CZQ5BBdEtfiuK3ahSCuwDwP70xmzuTTLZ6kYo0KIWb3y515rkjaO0jJaXJEB2AAgOsMq%2BJBMsBQiD8dU8JfzDhfps2oNN48jIJy%2FilOUBlNC2e9FZL0UGygfYHWQ3SAaU%2FoBEpGHV03G0g4IwarYSbH8ado5gA4rlG9eA2BDap45n8O39KokJt1r7g6rinmZy0IpAQzc7o9lbkLQhH0iUM%2BLaBPS3CdkB2DMdMnBv1ELf3YfaZoZ5Z%2BXj%2FPy8pvi6AsPjfBLeL2Vx7GQN%2FzqV%2Bm9b0Qqi9LCb18BeVHrDFxm1B917S%2F%2F1CuHv7jj%2F%2B%2BE6WNvv16hcXdHpnemGH3z9HAnbofx%2F%2Bu7kdvzGX6x3Q%2FdD8DeIt%2F8l4eCP0nPyC%2BF%2F6%2FLCr08rD2F%2BZ9zyTgl6%2FqfSr75guPUe5%2FAQ%3D%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E
