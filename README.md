# Desafio QA – Teste da Aplicação de Cursos

## 1. Objetivo da aplicação

A aplicação parece ter como objetivo permitir o gerenciamento simples de cursos, possibilitando que usuários realizem o cadastro de novos cursos e visualizem os cursos cadastrados em uma listagem.

A funcionalidade principal é composta por dois módulos:

- Cadastro de cursos
- Listagem de cursos

---

# 2. Principais fluxos disponíveis

Durante a análise exploratória da aplicação foram identificados os seguintes fluxos principais:

### Cadastro de curso
Permite que o usuário insira informações sobre um curso através de um formulário e realize o cadastro no sistema.

### Listagem de cursos
Exibe os cursos cadastrados e permite a exclusão de registros através de um botão de exclusão.

---

# 3. Pontos mais críticos do sistema para teste

Durante a análise foram identificados alguns pontos considerados críticos:

- Validação dos campos do formulário de cadastro
- Consistência das datas (data de início e data de fim)
- Persistência dos dados cadastrados
- Funcionamento correto da exclusão de cursos
- Atualização da listagem após ações do usuário

Esses pontos são críticos pois impactam diretamente na integridade dos dados e na experiência do usuário.

---

# 4. Criação de cenários e casos de teste

Com base na análise da aplicação, foram criados cenários e casos de teste para validar:

- Fluxo principal de cadastro de curso
- Listagem de cursos
- Cenários negativos
- Validações de campos
- Comportamentos inesperados

Os cenários e casos de teste foram documentados em uma planilha no Google Sheets.

📄 Planilha de testes:  
LINK: https://docs.google.com/spreadsheets/d/1gr1vJtH73B5hLW2SbxAfaFAF3-7spBhEoBFHaDFlp5A/edit?usp=sharing

---

# 5. Execução dos testes

Os cenários de teste foram executados diretamente na aplicação.

Durante a execução foram registrados:

- Resultado obtido
- Status do teste (Passou/Falhou)
- Evidências da execução

📁 Evidências dos testes:  
LINK: https://docs.google.com/spreadsheets/d/1psgjssMwQT3rUi6BFTNOusJAI4jxQWAwkUuF-OycvmY/edit?usp=sharing

---

# 6. Bugs encontrados

Durante a execução dos testes foram identificados alguns problemas na aplicação.

Principais bugs encontrados:

### 1. Sistema permite cadastro de cursos com campos vazios

Impacto: dados inconsistentes podem ser cadastrados no sistema.

---

### 2. Sistema permite cadastro com data de fim sem data de início

Impacto: inconsistência na lógica temporal dos cursos.

---

### 3. Sistema permite cadastro com data de início sem data de fim

Impacto: dados incompletos podem ser registrados.

---

### 4. Botão de exclusão não remove o curso da listagem

Impacto: funcionalidade de exclusão não funciona corretamente, podendo gerar inconsistência entre interface e banco de dados.

---

Os detalhes completos dos bugs estão documentados na planilha de testes.