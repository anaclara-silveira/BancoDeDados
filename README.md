# Projeto SQL -- Sistema Hospitalar

## 📌 Descrição do Projeto

Este repositório contém a implementação completa de um sistema de banco
de dados relacional para um ambiente hospitalar (mini-mundo), incluindo:

-   Modelo lógico baseado no MER fornecido.
-   Scripts SQL de criação das tabelas (DDL).
-   Scripts de inserção (DML: INSERT).
-   Consultas SQL (SELECT).
-   Comandos de atualização (UPDATE) e remoção (DELETE).

------------------------------------------------------------------------

## 🏥 Mini‑mundo (Resumo)

O hospital registra:

-   **Pacientes** que realizam **consultas**.
-   Cada consulta é atendida por um **médico**.
-   Consultas podem **gerar exames**.
-   Pacientes podem ser **internados**, e a internação envolve um
    **médico responsável** e um **quarto**.
-   Os dados devem garantir integridade referencial conforme o modelo
    lógico.

------------------------------------------------------------------------

# 📄 1. Script DDL (Criação das Tabelas)

``` sql
CREATE DATABASE hospital;
USE hospital;

CREATE TABLE paciente (
    cpf_paciente CHAR(11) PRIMARY KEY,
    nome VARCHAR(100),
    data_nascimento DATE,
    telefone VARCHAR(15),
    endereco VARCHAR(255),
    convenio VARCHAR(255)
);

CREATE TABLE medico (
    crm_med VARCHAR(6) PRIMARY KEY,
    nome VARCHAR(100),
    horario_trabalho TIME,
    telefone VARCHAR(15),
    especialidade VARCHAR(255)
);

CREATE TABLE quarto (
    num_quarto INT PRIMARY KEY,
    tipo VARCHAR(100),
    status INT
);

CREATE TABLE consulta (
    consulta_id INT PRIMARY KEY,
    cpf_paciente CHAR(11),
    data DATE,
    crm_med VARCHAR(6),
    horario TIME,
    sintomas VARCHAR(255),
    diagnostico VARCHAR(255),
    prescricao VARCHAR(255),
    FOREIGN KEY (cpf_paciente) REFERENCES paciente(cpf_paciente),
    FOREIGN KEY (crm_med) REFERENCES medico(crm_med)
);

CREATE TABLE exame (
    exame_id INT PRIMARY KEY,
    consulta_id INT,
    resultado VARCHAR(1024),
    nome VARCHAR(128),
    data DATE,
    FOREIGN KEY (consulta_id) REFERENCES consulta(consulta_id)
);

CREATE TABLE internacao (
    internacao_id INT PRIMARY KEY,
    num_quarto INT,
    cpf_paciente CHAR(11),
    crm_med VARCHAR(6),
    data_entrada DATE,
    data_saida DATE,
    motivo VARCHAR(1024),
    status INT,
    FOREIGN KEY (num_quarto) REFERENCES quarto(num_quarto),
    FOREIGN KEY (cpf_paciente) REFERENCES paciente(cpf_paciente),
    FOREIGN KEY (crm_med) REFERENCES medico(crm_med)
);
```

------------------------------------------------------------------------

# 📄 2. Script INSERT (Povoamento)

``` sql
INSERT INTO paciente VALUES
('11111111111', 'João Silva', '1985-04-10', '11999990000', 'Rua das Flores, 123', 'Unimed'),
('22222222222', 'Maria Oliveira', '1990-08-21', '11988889999', 'Av Paulista, 500', 'Sulamérica'),
('33333333333', 'Carlos Souza', '1978-02-14', '11997776666', 'Rua Azul, 45', 'Amil');

INSERT INTO medico VALUES
('123456', 'Dr. Marcos Lima', '08:00', '1130303030', 'Cardiologia'),
('654321', 'Dra. Ana Costa', '10:00', '1140404040', 'Ortopedia');

INSERT INTO quarto VALUES
(101, 'Enfermaria', 1),
(102, 'Apartamento', 0),
(201, 'UTI', 1);

INSERT INTO consulta VALUES
(1, '11111111111', '2025-01-10', '123456', '09:30', 'Dor no peito', 'Angina', 'AAS 100mg'),
(2, '22222222222', '2025-01-11', '654321', '11:00', 'Dor no joelho', 'Inflamação', 'Antiinflamatório'),
(3, '33333333333', '2025-01-12', '123456', '14:00', 'Cansaço', 'Avaliação geral', 'Exames solicitados');

INSERT INTO exame VALUES
(10, 1, 'Alterações leves', 'Eletrocardiograma', '2025-01-10'),
(11, 2, 'Normal', 'Raio-X', '2025-01-11'),
(12, 3, 'Pendente', 'Hemograma', '2025-01-12');

INSERT INTO internacao VALUES
(1, 201, '11111111111', '123456', '2025-01-10', NULL, 'Crise cardíaca', 1),
(2, 102, '22222222222', '654321', '2025-01-11', '2025-01-13', 'Tratamento ortopédico', 0);
```

------------------------------------------------------------------------

# 🔍 3. SELECTs (Consultas)

``` sql
SELECT p.nome, c.consulta_id, c.data, c.sintomas
FROM paciente p
JOIN consulta c ON p.cpf_paciente = c.cpf_paciente
ORDER BY c.data;

SELECT e.exame_id, e.nome AS exame, p.nome AS paciente, m.nome AS medico
FROM exame e
JOIN consulta c ON e.consulta_id = c.consulta_id
JOIN paciente p ON c.cpf_paciente = p.cpf_paciente
JOIN medico m ON c.crm_med = m.crm_med;

SELECT num_quarto, tipo
FROM quarto
WHERE status = 1;

SELECT i.internacao_id, p.nome, q.num_quarto, i.data_entrada
FROM internacao i
JOIN paciente p ON i.cpf_paciente = p.cpf_paciente
JOIN quarto q ON i.num_quarto = q.num_quarto
WHERE i.status = 1;

SELECT m.especialidade, COUNT(*) AS total
FROM consulta c
JOIN medico m ON c.crm_med = m.crm_med
GROUP BY m.especialidade;
```

------------------------------------------------------------------------

# ✏ 4. UPDATEs

``` sql
UPDATE paciente
SET telefone = '11999998888'
WHERE cpf_paciente = '11111111111';

UPDATE quarto
SET status = 0
WHERE num_quarto = 101;

UPDATE exame
SET resultado = 'Normal'
WHERE exame_id = 12;
```

------------------------------------------------------------------------

# 🗑 5. DELETEs

``` sql
DELETE FROM exame
WHERE exame_id = 11;

DELETE FROM consulta
WHERE consulta_id = 2;

DELETE FROM internacao
WHERE internacao_id = 2;
```

------------------------------------------------------------------------

# 📘 Como Executar

1.  Clone o repositório
2.  Abra o **MySQL Workbench** ou similar
3.  Execute primeiro o DDL.
4.  Depois rode o script de INSERT.
5.  Execute os scripts de SELECT, UPDATE e DELETE conforme desejar


