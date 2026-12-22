# Régua & Machado — Barbearia

> **Projeto Interdisciplinar de Computação I (PIC I) | Engenharia de Computação | EEP/FUMEP**  
> Protótipo acadêmico para gestão de atendimentos em barbearia.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB%20%2F%20MySQL-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/status-prot%C3%B3tipo%20acad%C3%AAmico-orange)

## Sobre o projeto

O **Régua & Machado — Barbearia** é um sistema desenvolvido em equipe para apoiar a rotina de uma barbearia. O protótipo reúne cadastro de clientes, agendamento de serviços, organização da agenda dos profissionais e registro de movimentações financeiras.

O projeto foi desenvolvido como atividade da disciplina **Projeto Interdisciplinar de Computação I (PIC I)**, no curso de Engenharia de Computação da EEP/FUMEP. A aplicação foi pensada para execução local e fins acadêmicos, não como um produto pronto para produção.

## Equipe e autoria

- Murillo Gonçalves Oliveira de Souza
- Luca Coppi Barros
- Lucas Araújo Alves
- Felipe Adriano Zen
- Mariana de Moraes Ramos
- Marcos Paulo dos Santos

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| PHP 8.2 | Lógica da aplicação e processamento das operações |
| PDO | Acesso ao banco de dados |
| MariaDB / MySQL | Persistência dos dados |
| Apache / XAMPP | Ambiente de execução local |
| HTML, CSS e JavaScript | Estrutura, apresentação e interatividade |
| Bootstrap 5.3.3 | Componentes e estilos da interface via CDN |

> É necessária conexão com a internet para carregar o Bootstrap pela CDN.

## Funcionalidades

- Cadastro e seleção de clientes.
- Consulta e seleção de serviços e profissionais cadastrados.
- Agendamentos com múltiplos serviços e profissionais.
- Cálculo da duração, horário final e valor total do atendimento.
- Validação do expediente adotado (08:00–19:00) e verificação de conflitos de horários.
- Visualização da agenda por data e profissional.
- Alteração do status dos agendamentos.
- Controle de caixa com lançamentos de entrada e saída.
- Registro do recebimento de agendamentos, evitando duplicação pelo fluxo normal da interface.

## Demonstração

As capturas abaixo mostram as principais telas da aplicação em execução local. As imagens estão armazenadas na pasta [`imagens/`](./imagens/) deste repositório.

### Tela inicial

![Tela inicial do sistema, com acesso à agenda, ao agendamento e ao caixa](./imagens/tela_inicial.png)

### Agenda

![Agenda do dia, organizada por horário e profissional](./imagens/agenda.png)

### Agendamento

![Tela de cadastro de cliente e agendamento de múltiplos serviços](./imagens/agendamento.png)

### Caixa

![Controle de caixa, lançamento manual e saldo do dia](./imagens/caixa.png)

> As capturas foram feitas em ambiente local, sem dados reais de clientes. O documento PDF de apresentação não faz parte deste repositório; ele será disponibilizado separadamente.

## Requisitos

- Windows com XAMPP ou ambiente equivalente.
- Apache e PHP 8.2.
- MariaDB ou MySQL.
- Extensão PHP PDO MySQL habilitada.
- Navegador atualizado.
- Porta e serviço de banco de dados disponíveis. Evite conflitos entre instalações simultâneas de MySQL e MariaDB.

## Instalação e execução

1. Instale o [XAMPP](https://www.apachefriends.org/) e inicie os serviços **Apache** e **MySQL** pelo painel de controle.
2. Copie os arquivos do repositório para a pasta `C:\xampp\htdocs\regua-machado-barbearia-main\`. Mantenha os arquivos PHP e HTML na raiz dessa pasta.
3. Acesse o [phpMyAdmin](http://localhost/phpmyadmin/).
4. Para uma **instalação limpa**, abra a aba **SQL** e execute o arquivo `Database.sql` em um ambiente sem tabelas anteriores do projeto. O script cria o banco `forja_corte_dev`, seis tabelas e os cadastros iniciais de seis profissionais e seis serviços.
5. Confira as configurações de conexão em `Config.php`:
   - Host: `localhost`
   - Banco: `forja_corte_dev`
   - Usuário e senha: conforme a configuração local do MySQL/MariaDB.

   Por padrão, o projeto utiliza o usuário `root` com senha vazia, exclusivamente para desenvolvimento local. Não utilize essas credenciais em produção.
6. Abra [http://localhost/regua-machado-barbearia-main/](http://localhost/regua-machado-barbearia-main/).

> **Atenção:** não execute o script de instalação limpa sobre uma base já preenchida. Faça backup antes de qualquer restauração. O banco de testes completo não foi publicado neste repositório para evitar exposição de cadastros e movimentações; caso seja necessário compartilhá-lo para avaliação, utilize apenas dados fictícios.

## Estrutura do projeto

| Arquivo ou diretório | Responsabilidade |
|---|---|
| `index.php` / `Pagina_inicial.html` | Entrada e navegação da aplicação |
| `Agendamento.php` | Formulário de agendamento |
| `Cad_Cli.php` | Cadastro de clientes |
| `Processar_agendamento.php` | Validações e persistência dos agendamentos |
| `Coresatt.php` | Agenda e atualização de status |
| `Caixa.php` | Movimentações financeiras |
| `Config.php` | Conexão com o banco e consultas auxiliares |
| `Database.sql` | Criação do banco para instalação limpa |
| `imagens/` | Capturas de tela utilizadas nesta documentação |

## Testes e limitações conhecidas

Foram realizados testes manuais no XAMPP envolvendo cadastro, múltiplos serviços, conflitos de horário, limites do expediente, agenda e caixa.

Limitações conhecidas da versão acadêmica:

- Não há suíte de testes automatizados.
- Não foram realizados testes completos de segurança e concorrência.
- Não há autenticação de usuários.
- Não há suporte a pagamento parcial.
- O status é controlado no nível do agendamento, sem controle independente por serviço.

## Contexto acadêmico e uso

Este repositório documenta a versão acadêmica do projeto, desenvolvido em equipe para o **Projeto Interdisciplinar de Computação I (PIC I)**. O sistema deve ser utilizado em ambiente local e com dados fictícios.

**Não utilize dados reais de clientes nem exponha a aplicação à internet sem uma revisão de segurança, implementação de autenticação e adequação das configurações do ambiente.**
