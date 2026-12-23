# Cabeleila --- Gestão simples para salão de beleza

**Português** | [English](README.en.md)

## Descrição

O Cabeleila é um sistema de agendamento e gestão de clientes para profissionais de beleza que trabalham sozinhos. O foco é simplificar o dia a dia, com cadastro e acesso rápidos: o cliente só precisa informar o número de telefone.

## Sumário

- [Público e objetivo](#público-e-objetivo)
- [Como funciona](#como-funciona)
- [Tecnologias](#tecnologias)
- [Regras de negócio](#regras-de-negócio)
- [Instalação](#instalação)
- [Telas](#telas)
- [Dicas de implantação](#dicas-de-implantação)
- [Tarefas agendadas](#tarefas-agendadas)
- [Contribuição](#contribuição)
- [Sobre](#sobre)

## Público e objetivo

- **Público:** cabeleireiros e outros profissionais de beleza independentes que precisam de uma ferramenta simples para agendar atendimentos e cuidar dos clientes.
- **Objetivo:** facilitar o cadastro e o agendamento. O cliente entra ou se cadastra com um único número de telefone, o que reduz a digitação para quem chega na hora e para quem já é cliente.

## Como funciona

- **Acesso por telefone:** o cliente é identificado pelo número. Ao informar o telefone, o sistema encontra o cadastro existente ou cria um novo, com o mínimo de dados.
- **Agendamentos e serviços:** cada agendamento pode ter um ou mais serviços cadastrados no sistema.
- **Autonomia do cliente:** o cliente agenda, vê os próximos horários e faz alterações, dentro do prazo permitido.
- **Horários disponíveis:** o administrador informa quando atende, e o sistema só aceita agendamentos nesses horários.
- **Painel administrativo:** clientes, serviços, horários e agendamentos em um só lugar, com interface responsiva em Vue e Blade.

## Tecnologias

O projeto é um monólito moderno: o Inertia.js liga o back-end em Laravel ao front-end reativo em Vue, sem precisar de uma API separada.

**Back-end:**
- PHP 8.3
- Laravel (v13.x)
- PostgreSQL (banco de dados)

**Front-end:**
- Vue.js 3 (Composition API)
- Inertia.js (v2.0)
- Tailwind CSS (estilos)
- PrimeVue (componentes de interface)

**Ferramentas e ambiente:**
- Vite (build do front-end)
- Node.js e NPM
- Composer

## Regras de negócio

1. **Identificação por telefone:** o número de telefone é único para cada cliente. Se ele já existe, o cliente entra no sistema. Se não, um novo cadastro é criado com esse número.
2. **Sem senha para clientes:** o acesso é propositalmente simples, só com o telefone, para agilizar o atendimento no salão.
3. **Um único administrador:** o sistema atende um só profissional. Agendamentos, serviços e horários pertencem a uma agenda central, gerenciada pela conta de administrador.
4. **Regras dos agendamentos:**
    - Devem estar dentro dos horários definidos pelo administrador (tabela `availabilities`).
    - Não podem se sobrepor.
    - Podem incluir vários serviços.
5. **Alterações e cancelamentos:** o cliente pode ver, alterar ou cancelar os próximos agendamentos **até 48 horas (2 dias) antes** do horário marcado. Depois disso, precisa falar com o administrador.
6. **Atualização automática de status:** agendamentos passados são marcados pelo sistema como "concluídos" ou "cancelados", o que mantém o painel em dia.
7. **Integridade dos dados:** a exclusão de um serviço ou cliente é propagada ou impedida conforme as regras do banco (veja as migrations em `database/migrations`).

## Instalação

### Pré-requisitos

- PHP 8.3+
- Composer
- Node.js 18+ e `npm`
- PostgreSQL

### Ambiente de desenvolvimento

1. Clone o repositório e entre na pasta do projeto:

   ```bash
   git clone https://github.com/DaviJat/cabeleila-app.git cabeleila-app && cd cabeleila-app
   ```

2. Instale as dependências do PHP:

   ```bash
   composer install
   ```

3. Instale as dependências do Node e inicie o front-end:

   ```bash
   npm install
   npm run dev
   ```

4. Em outro terminal, crie o arquivo de ambiente e a chave da aplicação:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. No `.env`, configure o banco de dados e o contato do administrador:

   ```env
   DB_CONNECTION=pgsql
   DB_HOST=127.0.0.1
   DB_PORT=5432
   DB_DATABASE=leila_db_example
   DB_USERNAME=your_username
   DB_PASSWORD=your_password

   # Número do administrador para atendimento aos clientes
   WHATSAPP_ADMIN_NUMBER="(11) 99999-9999"
   ```

6. Crie as tabelas e os dados iniciais:

   ```bash
   php artisan migrate --seed
   ```

7. Inicie a aplicação:

   ```bash
   php artisan serve --host=127.0.0.1 --port=8000
   ```

### Build de produção

```bash
composer install --optimize-autoloader --no-dev
npm ci
npm run build
php artisan migrate --force
```

## Telas

### 🏠 Página inicial

<img width="1477" height="903" alt="image" src="https://github.com/user-attachments/assets/65de59b6-4785-4a1f-8dc0-5873564d83d8" />

### 📱 Fluxo do cliente

<img width="1477" height="903" alt="image" src="https://github.com/user-attachments/assets/d8b7fad8-9ac7-40ca-a413-4b34c4571d80" />

<img width="1477" height="903" alt="image" src="https://github.com/user-attachments/assets/43ee4708-4e01-44b6-ae3a-3c725f95b37a" />

<img width="1477" height="903" alt="image" src="https://github.com/user-attachments/assets/d9838336-9307-412d-b95f-a3c7e0840602" />

### 💻 Painel do administrador

<img width="1477" height="903" alt="image" src="https://github.com/user-attachments/assets/d55ae3ed-4e3d-48e5-a907-7e88d0614fda" />

### 💻 Agenda do administrador

<img width="1477" height="903" alt="image" src="https://github.com/user-attachments/assets/e699d0c9-ff8b-4c8f-ab4e-84b8e3a41748" />

## Dicas de implantação

- Use valores próprios de cada ambiente no `.env` e nunca faça commit de credenciais.
- Ative o cache em produção: `php artisan config:cache && php artisan route:cache && php artisan view:cache`.
- Configure o Cron do servidor para executar o agendador do Laravel. Ele é necessário para concluir ou cancelar os agendamentos passados.

## Tarefas agendadas

O sistema usa o Laravel Scheduler para atualizar o status dos agendamentos passados para "concluído" ou "cancelado".

Em desenvolvimento, execute este comando em outro terminal para manter o agendador ativo:

```bash
php artisan schedule:work
```

## Contribuição

Para sugerir mudanças, abra uma issue ou envie um PR. Mantenha cada mudança focada em um só assunto.

## Sobre

*O projeto foi desenvolvido originalmente como desafio técnico do processo seletivo da DSIN e depois se tornou público.*
