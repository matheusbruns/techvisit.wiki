## **Modelo C4 - Contexto**
O diagrama a seguir representa a **Visão de Contexto** do sistema TechVisit, utilizando o **Modelo C4**. Esse modelo ajuda a visualizar a arquitetura de sistemas em diferentes níveis de abstração, começando pelo contexto geral.

![image](https://github.com/user-attachments/assets/f5c8a360-5d61-461b-a63d-ee3d13d9bced)

Este diagrama descreve:

1. **Atores externos:**
   - Representa quem ou o que interage com o sistema.
   - No caso, o **Usuário** é o principal ator, que representa uma pessoa utilizando o sistema.

2. **O sistema principal:**
   - O sistema TechVisit é o foco principal deste modelo e está descrito como um **Software System**.
   - Ele permite o gerenciamento de visitas técnicas residenciais.

3. **Relacionamentos:**
   - A seta indica a interação entre o ator e o sistema. Neste caso, o **Usuário** **"utiliza"** o **TechVisit** para gerenciar visitas técnicas.

## **Modelo C4 - Contêiner**

Este diagrama representa a **Visão de Contêiner** do sistema TechVisit, que detalha os principais componentes do sistema e suas interações.
![image](https://github.com/user-attachments/assets/008a3ea8-54aa-4777-bb3e-de932d3f4065)

### **Descrição do Diagrama**

1. **Usuário [Pessoa]:**
   - Representa a pessoa que utiliza o sistema.
   - **Descrição:** "Usuário do sistema".

2. **Front-End [Container: React JS]:**
   - É a interface visual do sistema, onde o usuário interage diretamente.
   - **Descrição:** "Interface Visual do Sistema".
   - **Relação:** O usuário interage com o front-end, que faz requisições para a API.

3. **API - Back-End [Container: SpringBoot]:**
   - Responsável por processar as requisições do front-end e gerenciar a lógica do sistema.
   - **Descrição:** "Envia informações para o front-end via requisições HTTP e se conecta ao banco de dados".
   - **Relação:** O front-end faz requisições para o back-end, que se conecta ao banco de dados.

4. **Banco de Dados [Database: Postgres Database]:**
   - Onde todas as informações do sistema são armazenadas e recuperadas.
   - **Descrição:** "Banco de dados onde todas as informações do sistema são armazenadas".
   - **Relação:** A API se conecta ao banco de dados para salvar ou recuperar informações.

## Diagrama de Caso de Uso
O diagrama de Casos de Uso está dividido em 2 diagramas, um para tratar apenas dos cadastros e o outro para a gestão das visitas.

### UC: Cadastros:
![UC - cadastros](https://github.com/user-attachments/assets/b8baeceb-592a-4d00-ace7-bd5abfb5ba9b)

### UC: Gestão das Visitas Técnicas:
![UC - gestão](https://github.com/user-attachments/assets/c027f875-903f-4a65-8abd-34af7e26e28c)

## **Modelo Entidade-Relacional (MER)**
![image](https://github.com/user-attachments/assets/af3ee41f-d503-407a-956c-117653628732)

O diagrama representa o modelo entidade-relacional do sistema. Abaixo estão as explicações das entidades e seus relacionamentos:
---

## **Entidades e Atributos**

### **1. technicians**
- **Descrição:** Armazena informações sobre os técnicos cadastrados.
- **Atributos:**
  - `id`: Identificador único do técnico.
  - `cpf`: Cadastro de Pessoa Física do técnico.
  - `email`: Endereço de e-mail do técnico.
  - `name`: Nome completo do técnico.
  - `phone_number`: Número de telefone do técnico.
  - `organization_id`: Relacionamento com a organização à qual o técnico pertence.
  - `user_id`: Relacionamento com o usuário associado ao técnico.

---

### **2. users**
- **Descrição:** Contém informações sobre os usuários do sistema.
- **Atributos:**
  - `id`: Identificador único do usuário.
  - `active`: Indica se o usuário está ativo.
  - `creation_date`: Data de criação do usuário.
  - `login`: Nome de usuário utilizado para login.
  - `password`: Senha do usuário.
  - `role`: Função do usuário no sistema.
  - `organization_id`: Relacionamento com a organização à qual o usuário pertence.

---

### **3. organizations**
- **Descrição:** Representa as empresas que utilizam o sistema.
- **Atributos:**
  - `id`: Identificador único da organização.
  - `creation_date`: Data de criação da organização.
  - `expiration_date`: Data de expiração da organização.
  - `external_code`: Código externo para identificação.
  - `name`: Nome da organização.

---

### **4. customers**
- **Descrição:** Armazena informações dos clientes cadastrados no sistema.
- **Atributos:**
  - `id`: Identificador único do cliente.
  - `cpf`: Cadastro de Pessoa Física do cliente.
  - `first_name`: Nome do cliente.
  - `last_name`: Sobrenome do cliente.
  - `phone_number`: Número de telefone do cliente.
  - `cep`, `street`, `number`, `complement`, `neighborhood`, `city`, `state`: Endereço completo do cliente.
  - `organization_id`: Relacionamento com a organização responsável pelo cliente.

---

### **5. visit_schedules**
- **Descrição:** Representa as visitas agendadas no sistema.
- **Atributos:**
  - `id`: Identificador único da visita.
  - `description`: Descrição da visita.
  - `start_date` e `end_date`: Datas de início e término da visita.
  - `price`: Preço do serviço.
  - `comment`: Comentários adicionais sobre a visita.
  - `cep`, `street`, `number`, `complement`, `neighborhood`, `city`, `state`: Endereço onde a visita será realizada.
  - `customer_id`: Relacionamento com o cliente associado à visita.
  - `organization_id`: Relacionamento com a organização responsável pela visita.
  - `technician_id`: Relacionamento com o técnico responsável pela visita.
  - `status`: Status da visita (ex.: agendada, concluída, cancelada).

---

## **Relacionamentos**

1. **organizations ↔ users**:
   - Uma organização pode ter múltiplos usuários associados.
   - Relacionamento mapeado pelo atributo `organization_id`.

2. **organizations ↔ technicians**:
   - Uma organização pode ter vários técnicos.
   - Relacionamento mapeado pelo atributo `organization_id`.

3. **organizations ↔ customers**:
   - Uma organização pode cadastrar múltiplos clientes.
   - Relacionamento mapeado pelo atributo `organization_id`.

4. **users ↔ technicians**:
   - Um técnico pode estar associado a um usuário do sistema.
   - Relacionamento mapeado pelo atributo `user_id`.

5. **visit_schedules ↔ customers**:
   - Cada visita está vinculada a um cliente.
   - Relacionamento mapeado pelo atributo `customer_id`.

6. **visit_schedules ↔ technicians**:
   - Cada visita está vinculada a um técnico responsável.
   - Relacionamento mapeado pelo atributo `technician_id`.

7. **visit_schedules ↔ organizations**:
   - Cada visita está associada a uma organização.
   - Relacionamento mapeado pelo atributo `organization_id`.

---

# **Requisitos do Sistema TechVisit**

## **Requisitos Funcionais**
Os requisitos funcionais descrevem as funcionalidades que o sistema deve oferecer para atender às necessidades dos usuários.

### **1. Gestão de Empresas**
- RF01: O sistema deve permitir que administradores cadastrem novas empresas.
- RF02: O sistema deve permitir a edição e exclusão de empresas cadastradas.

### **2. Gestão de Usuários**
- RF03: O sistema deve permitir o cadastro de usuários vinculados a uma organização.
- RF04: O sistema deve permitir que os administradores desativem ou reativem contas de usuários.
- RF05: O sistema deve autenticar os usuários com login e senha.

### **3. Gestão de Técnicos**
- RF06: O sistema deve permitir o cadastro de técnicos vinculados a uma organização.
- RF07: O sistema deve permitir criar usuários para os técnicos.

### **4. Gestão de Clientes**
- RF08: O sistema deve permitir o cadastro de clientes com suas informações completas, incluindo endereço e CPF.
- RF09: O sistema deve permitir a busca e edição de informações dos clientes.

### **5. Agendamento de Visitas**
- RF10: O sistema deve permitir que gestores agendem visitas técnicas, associando técnicos e clientes.
- RF11: O sistema deve permitir a inclusão de comentários e preços para cada visita técnica.
- RF12: O sistema deve exibir o status de cada visita (agendada, concluída, cancelada).

### **6. Acesso ao Quadro Geral**
- RF13: O sistema deve exibir um quadro geral para gestores visualizarem todas as visitas agendadas em um período específico.
- RF14: O quadro geral deve permitir a filtragem por técnico, cliente e status das visitas.

### **7. Relatórios**
- RF15: O sistema deve gerar relatórios de visitas técnicas realizadas, agrupados por técnico ou cliente.
- RF16: O sistema deve permitir exportar relatórios em formato PDF ou Excel.

---

## **Requisitos Não Funcionais**
Os requisitos não funcionais descrevem os aspectos de qualidade e as restrições técnicas do sistema.

### **1. Desempenho**
- RNF01: O sistema deve ser capaz de processar até 1000 agendamentos simultâneos sem degradação de desempenho.
- RNF02: O tempo de resposta para operações de busca e listagem deve ser inferior a 2 segundos.

### **2. Disponibilidade**
- RNF03: O sistema deve estar disponível 99,9% do tempo, exceto durante as janelas programadas de manutenção.

### **3. Segurança**
- RNF04: O sistema deve utilizar autenticação baseada em JWT (JSON Web Token).
- RNF05: As senhas dos usuários devem ser armazenadas de forma criptografada.
- RNF06: Todas as comunicações entre cliente e servidor devem ser feitas por HTTPS.

### **4. Escalabilidade**
- RNF07: O sistema deve suportar o crescimento do número de usuários e organizações sem comprometer o desempenho.
- RNF08: A arquitetura deve permitir a adição de novos módulos ou funcionalidades com impacto mínimo.

### **5. Usabilidade**
- RNF09: O sistema deve ser acessível via dispositivos móveis e navegadores modernos.
- RNF10: A interface deve ser intuitiva, utilizando boas práticas de design de experiência do usuário (UX).

### **6. Armazenamento**
- RNF11: Os dados devem ser armazenados em um banco de dados PostgreSQL.

---
