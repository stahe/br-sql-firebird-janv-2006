# Introdução à linguagem SQL com o SGBD Firebird

➡️ Curso relacionado: **[Introdução à linguagem SQL com o SGBD Firebird](https://stahe.github.io/br-sql-firebird-janv-2006/)**

## Visão geral

Este documento é uma introdução à linguagem **SQL (Structured Query Language)** aplicada ao **sistema de gerenciamento de banco de dados Firebird**.
Trata-se de uma adaptação de um documento educacional mais antigo, escrito em **1991 para o Oracle**, que, por sua vez, foi amplamente inspirado na documentação oficial da Oracle e no livro:

* *SQL – Iniciação, programação e domínio*
  de **Christian Marée** e **Guy Ledant**, publicado pela Eyrolles. 

O SQL é uma **linguagem padrão que permite criar, manter e consultar bancos de dados relacionais**.
A linguagem é, em grande parte, independente do sistema de gerenciamento de banco de dados (SGBD) utilizado, embora alguns SGBDs introduzam suas próprias extensões. 

## Por que o Firebird?

Os exemplos neste documento utilizam o **SGBD Firebird**.
Essa escolha se deve a uma característica que é particularmente prática em um contexto educacional: um banco de dados Firebird pode **ser armazenado em um único arquivo**.

Isso permite, por exemplo:

* copiar facilmente um banco de dados para um **pen drive**;
* utilizá-lo em **diferentes computadores** (em casa, na universidade, no laboratório);
* trabalhar sem uma infraestrutura complexa;

## Compatibilidade com SQL

Embora os exemplos tenham sido escritos para o Firebird, a maioria pode ser reproduzida com outros sistemas de gerenciamento de bancos de dados relacionais, por exemplo:

* MySQL
* PostgreSQL
* Firebird
* SQL Server Express
* Microsoft Access
* Oracle

Todos esses sistemas utilizam SQL, às vezes com **variações ou extensões específicas do produto**. 

## Público-alvo

Este documento destina-se a:

* **iniciantes que desejam se familiarizar com o SQL**
* pessoas que **desejam refrescar os conceitos básicos da linguagem**

Ele se concentra no aprendizado do **SQL fundamental**.

## Fora do escopo deste documento

Certos aspectos foram deliberadamente deixados de fora:

* procedimentos armazenados
* programação avançada em SQL
* APIs de SQL
* gerenciamento de um SGBD

O objetivo é oferecer uma **introdução clara e passo a passo à linguagem SQL**. 
