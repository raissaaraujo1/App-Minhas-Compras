# MauiAppMinhasCompras

Aplicativo desenvolvido em .NET MAUI para gerenciamento de lista de compras.

## Funcionalidades

- Cadastro de produtos
- Edição de produtos
- Remoção de produtos
- Busca de produtos
- Atualização da lista
- Soma automática do valor total das compras
- Persistência de dados com banco local

## Tecnologias Utilizadas

- C#
- .NET MAUI
- XAML
- SQLite
- ObservableCollection

## Estrutura do Projeto

### Tela de Cadastro

A tela `CadastroProduto.xaml` permite:

- Informar descrição
- Informar quantidade
- Informar preço
- Salvar os dados no banco

Também é possível editar produtos existentes utilizando `BindingContext`.

### Tela de Lista

A tela `ListaProdutos.xaml` apresenta:

- Lista de produtos cadastrados
- Busca dinâmica com `SearchBar`
- Atualização da lista com Pull To Refresh
- Exclusão de itens
- Soma total das compras

## Conceitos Aprendidos

Durante o desenvolvimento deste projeto foram aprendidos:

- Criação de interfaces com XAML
- Navegação entre páginas
- Uso de `ToolbarItem`
- Data Binding
- Manipulação de eventos
- Uso de `ObservableCollection`
- CRUD com SQLite
- Programação assíncrona com `async/await`
- Uso de `ListView` e `DataTemplate`
- `ContextActions` para remoção de itens
- Busca dinâmica em listas
- Tratamento de exceções com `try/catch`

## Requisitos

Para executar este projeto é necessário:

- Visual Studio 2026 ou Visual Studio Insiders
- .NET MAUI instalado
- SDK do .NET compatível
- Emulador Android ou Windows habilitado

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/raissaaraujo1/App-Minhas-Compras.git
``` 
2. Abra o projeto no Visual Studio 2026 ou Visual Studio Insiders
3. Restaure os pacotes NuGet
4. Compile e execute o projeto
