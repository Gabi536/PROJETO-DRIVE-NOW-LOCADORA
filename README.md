# PROJETO-DRIVE-NOW-LOCADORA
Projeto de Administração de Banco de Dados no SQL Server (DrivenowDB) para gestão de locadora de veículos, com modelagem relacional, triggers de regras de negócio, controlo de acessos e importação via Excel/VBA.

# Drive Now Locadora — Projeto de Administração de Banco de Dados

Projeto prático de Administração de Banco de Dados (DBA) no **SQL Server** para o controlo de categorias, veículos, clientes, funcionários e locações da **Drive Now Locadora**.

## Principais Funcionalidades

- **Modelagem Relacional:** Tabelas `Categoria`, `Clientes`, `Funcionarios`, `Veiculos` e `Locacoes` com chaves primárias, estrangeiras e restrições `CHECK`.
- **Regras de Negócio via Triggers:**
  - Bloqueio de locação quando o veículo não está disponível e atualização automática do status para `Alugado`.
  - Atualização do status do veículo para `Disponível` quando a locação é finalizada.
  - Impedimento de mais de uma locação ativa simultânea para o mesmo veículo.
- **Consultas Gerenciais:** Listagem de veículos disponíveis e alugados, histórico de locações, quantidade por cliente, veículos sem locações, funcionário responsável e total faturado em locações finalizadas.
- **Segurança e Permissões:** Configuração de logins, utilizadores e permissões no banco de dados.
- **Importação de Dados via VBA:** Integração entre planilha Excel e SQL Server utilizando `ADODB`.

## Equipa do Projeto

Luis Felipe, Gabrielle Carlos, Matheus Fontinele, Danilo Farias e Maritza Cardoso — Curso de Administração de Banco de Dados (SENAC - SP).
