# 📘 TypeScript na Prática: Projeto Completo com Módulos

## 🚀 Visão Geral  
Este projeto tem como objetivo apresentar, na prática, a evolução de uma aplicação desenvolvida inicialmente em **JavaScript** e posteriormente refatorada para **TypeScript**, explorando suas vantagens, recursos de tipagem, modularização e boas práticas de organização de código.  

Ao longo do desenvolvimento, aplicamos conceitos fundamentais do **TypeScript** e entendemos como ele torna a construção de aplicações mais **segura, escalável e organizada**.

---

## 🛠️ Configuração do Ambiente  
- Instalação do **Node.js** e **npm/yarn**  
- Instalação do **TypeScript** de forma global ou local no projeto  
- Criação e configuração do arquivo **`tsconfig.json`** para compilar o código TypeScript  
- Configuração do ambiente de execução com **transpilação para JavaScript**

---

## 📑 Conceitos Abordados  

### 🔹 JavaScript e suas limitações  
- Desenvolvimento de uma solução inicial utilizando JavaScript puro.  
- Identificação de problemas como **falta de tipagem explícita**, **erros em tempo de execução** e **dificuldade de manutenção**.  

### 🔹 Refatoração para TypeScript  
- Conversão gradual da solução de JavaScript para TypeScript.  
- Vantagens percebidas: **tipagem estática, melhor autocompletar, detecção de erros em tempo de compilação**.  

### 🔹 Trabalhando com Tipos  
- Uso de **tipos primitivos** e tipagem explícita.  
- Criação de **tipos personalizados (Type Alias)**.  
- Implementação de **Arrays tipados**.  
- Aplicação e uso de **Enums** para representar estados e valores fixos.  

### 🔹 Organização e Estrutura do Projeto  
- Reorganização da estrutura de arquivos para melhorar a escalabilidade.  
- Definição clara de papéis e responsabilidades em cada módulo.  
- Uso de **módulos ES6 (import/export)** para compartilhar e reaproveitar código.  

### 🔹 Funcionalidades Implementadas  
- **Formatação de moedas e datas** nos padrões necessários.  
- **Armazenamento de dados com localStorage** para persistência da aplicação.  
- **Agrupamento de transações por data** para exibição organizada.  
- Ajustes no objeto **Date** para exibir corretamente as informações no front-end.  
- Construção da lógica do **componente Extrato**, seguindo o padrão aplicado nos demais componentes.  

---

## 📂 Estrutura Simplificada do Projeto  

```bash
📦 typescript-na-pratica
 ┣ 📂 src
 ┃ ┣ 📂 components
 ┃ ┃ ┗ 📜 Extrato.ts
 ┃ ┣ 📂 models
 ┃ ┃ ┗ 📜 Transacao.ts
 ┃ ┣ 📂 utils
 ┃ ┃ ┣ 📜 formatarData.ts
 ┃ ┃ ┗ 📜 formatarMoeda.ts
 ┃ ┗ 📜 index.ts
 ┣ 📜 tsconfig.json
 ┣ 📜 package.json
 ┗ 📜 README.md

 ```
---

## 🎯 Objetivos Alcançados
 
- Compreensão da importância da tipagem estática
- Aprendizado sobre tsconfig.json e sua função
- Uso de Type Alias, Arrays Tipados e Enums
- Organização modular com import/export
- Implementação de persistência no localStorage
- Construção de componentes reutilizáveis e manuteníveis

---

## 📌 Conclusão

O projeto demonstrou como é possível evoluir de um código simples em JavaScript para uma aplicação mais robusta, modular e confiável com TypeScript. Essa prática mostra a importância de boas práticas de organização, tipagem e modularização para criar sistemas escaláveis e de fácil manutenção.