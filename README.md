# 🚀 Laboratório Fluig – Formulário de Testes

## 📋 Sobre o Projeto

Este projeto tem como objetivo estudar e praticar o desenvolvimento de formulários personalizados na plataforma **TOTVS Fluig**, utilizando HTML, CSS, JavaScript, jQuery e Fluig Style Guide.

O formulário foi desenvolvido como um laboratório prático (*Hands-on*), reunindo diversos componentes visuais e funcionalidades utilizadas no desenvolvimento de processos e formulários corporativos.

A proposta é explorar os recursos disponíveis no Fluig, compreender o comportamento dos componentes e praticar a manipulação de elementos HTML através de JavaScript e jQuery.

## 🎯 Objetivos

- Praticar a construção de formulários utilizando HTML.
- Conhecer e aplicar os componentes do Fluig Style Guide.
- Trabalhar com eventos JavaScript e jQuery.
- Manipular elementos HTML dinamicamente.
- Implementar interações entre componentes.
- Explorar recursos visuais e componentes de interface.
- Praticar tabelas Pai x Filho.
- Compreender a integração entre HTML, JavaScript e recursos nativos do Fluig.

## 🛠️ Tecnologias e Bibliotecas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura do formulário |
| CSS3 | Estilização e personalização |
| JavaScript | Regras e comportamentos |
| jQuery | Manipulação do DOM e eventos |
| Bootstrap | Layout responsivo e componentes visuais |
| Fluig Style Guide | Componentes e identidade visual do Fluig |
| FLUIGC | Recursos nativos da interface Fluig |
| jQuery UI | Recursos complementares de interface |
| jQuery Fancytree | Construção de menus hierárquicos |

## 📚 Componentes e Funcionalidades Implementadas

### 1. Campos de Formulário

Implementação de diferentes tipos de campos HTML:

- Input Text.
- Input Number.
- Input Date.
- Input Email.
- Input Tel.
- Select.
- Textarea.
- Hidden Input.

### 2. Checkboxes e Radio Buttons

- Seleção de múltiplas opções.
- Seleção de uma única opção.
- Captura de eventos de alteração.
- Atualização dinâmica de Labels conforme a seleção.
- Identificação das opções selecionadas.

### 3. Switch / Toggle

Implementação de botões de alternância utilizando o Fluig Style Guide.

Variações de cores:
- Primary.
- Success.
- Info.
- Warning.
- Danger.

Também foram implementadas interações para atualizar mensagens conforme o estado do componente.

### 4. Abas (Tabs)

Navegação entre diferentes abas utilizando Bootstrap e Fluig Style Guide.

- Criação de abas.
- Organização de conteúdos.
- Navegação através de Radio Buttons.
- Ativação dinâmica de abas utilizando jQuery.

### 5. Dropdown

Menu suspenso para seleção de tipos de solicitações.

Exemplos:
- Cadastro de usuário.
- Solicitação de documento.
- Suporte de TI.

O valor selecionado é armazenado em um campo Hidden.

### 6. Botões e Eventos

Demonstração dos estilos de botões disponíveis:

- Default.
- Primary.
- Success.
- Info.
- Warning.
- Danger.
- Link.

Implementação de alteração dinâmica de classes CSS, textos e mensagens de retorno.

### 7. Treeview – Menu Hierárquico

Utilização da biblioteca **jQuery Fancytree** para criação de uma estrutura hierárquica.

Funcionalidades:
- Exibição de itens e subitens.
- Organização em pastas.
- Seleção de elementos.
- Captura do código e descrição do item selecionado.

### 8. Conversão de Valores

Implementação de uma função JavaScript para converter valores monetários do padrão brasileiro para o formato numérico decimal.

Exemplo:

- Entrada: `1.250,50`
- Resultado: `1250.50`

### 9. FLUIGC.toast

Utilização do componente nativo de notificações do Fluig.

Tipos de mensagens:
- Success.
- Warning.
- Info.

As notificações são apresentadas conforme as ações realizadas pelo usuário.

### 10. FLUIGC.messagePage

Implementação de uma página de mensagens utilizando o componente FLUIGC.messagePage.

Recursos explorados:
- Título e descrição.
- Mensagens de sucesso.
- Links de navegação.
- Ações personalizadas.
- Exibição e fechamento da mensagem.

### 11. Tooltips

Implementação de dicas contextuais utilizando HTML e CSS.

O objetivo é apresentar informações adicionais quando o usuário posiciona o mouse sobre determinados elementos.

### 12. Manipulação Dinâmica de Campos

Exemplos de manipulação de elementos através de JavaScript e jQuery:

- Atualização de Labels.
- Exibição e ocultação de campos.
- Limpeza de valores.
- Alteração de classes CSS.
- Contagem de caracteres.
- Confirmação de exclusão.
- Atualização dinâmica de conteúdos.

### 13. Listas e Badges

Utilização de componentes visuais para apresentação de listas e indicadores numéricos.

### 14. Formulário Pai x Filho

Implementação de uma tabela dinâmica de funcionários utilizando os recursos nativos do Fluig.

Funcionalidades:
- Inclusão dinâmica de registros com `wdkAddChild()`.
- Exclusão de registros com `fnWdkRemoveChild()`.
- Utilização de campos obrigatórios.
- Organização dos dados em estrutura tabular.

Campos implementados:
- Nome do funcionário.
- Idade.

### 15. Select Dinâmico

Preenchimento de um componente Select através de uma lista de objetos JavaScript.

Exemplo:
- Matrícula.
- Nome do usuário.
- Situação do usuário.

A função `preencherSelectUsuarios()` percorre a lista e adiciona dinamicamente as opções ao componente HTML.

### 16. Campos Condicionais

Exibição dinâmica de campos conforme o tipo de contratação selecionado.

- CLT: apresenta o campo CPF.
- PJ: apresenta o campo CNPJ.

Os campos não utilizados são ocultados e seus respectivos valores são limpos.

## 📂 Organização dos Arquivos

```text
LAB-FLUIG/
│
├── formulario.html
│
├── libPai_e_Filho.js
│
└── README.md
```

*Os nomes dos arquivos acima representam uma sugestão de organização. Ajuste conforme a estrutura real do repositório.*

## 💡 Conceitos de Programação Aplicados

Durante o desenvolvimento foram praticados conceitos importantes:

- Funções JavaScript.
- Manipulação do DOM.
- Seletores jQuery.
- Eventos `click`, `change` e `input`.
- Estruturas condicionais `if / else`.
- Arrays e objetos JavaScript.
- Iteração com `forEach()`.
- Manipulação de atributos e propriedades.
- Manipulação de classes CSS.
- Integração entre bibliotecas JavaScript.
- Manipulação de elementos HTML dinamicamente.

## 🚧 Evolução do Projeto

Este laboratório possui caráter educacional e continuará recebendo novos exemplos e funcionalidades conforme o avanço dos estudos sobre desenvolvimento Fluig.

Possíveis evoluções:

- Integração com Datasets Fluig.
- Consulta de usuários e grupos.
- Consumo de serviços REST.
- Eventos de formulário Fluig.
- Validações no servidor.
- Integração com processos BPM.
- Manipulação de dados através de JavaScript.
- Aprimoramento dos formulários Pai x Filho.

## 👨‍💻 Autor

Desenvolvido para fins de estudo e aprendizado da plataforma TOTVS Fluig.

**Tecnologias principais:** HTML5 | CSS3 | JavaScript | jQuery | Fluig Style Guide

---

⭐ Projeto desenvolvido com foco em aprendizado prático e evolução contínua no desenvolvimento de soluções utilizando TOTVS Fluig.
