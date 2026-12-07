<div align="center">

# 🔄 PHP + MySQL → XML & JSON

![PHP](https://shields.io)
![MySQL](https://shields.io)
![JSON](https://shields.io)
![XML](https://shields.io)
![jQuery](https://shields.io)

Projeto desenvolvido com **PHP**, **MySQL**, **PDO**, **JavaScript** e **jQuery**, com o objetivo de consultar dados armazenados em um banco de dados relacional e exportá-los para arquivos nos formatos **XML** e **JSON**.

A aplicação permite gerar arquivos estruturados a partir de consultas SQL, atualizar arquivos existentes, manipular documentos XML e JSON e disponibilizar cópias dos arquivos gerados.

</div>

---

## 📑 Índice

* [📌 Sobre o projeto](#-sobre-o-projeto)
* [✨ Funcionalidades](#-funcionalidades)
* [🛠️ Tecnologias utilizadas](#️-tecnologias-utilizadas)
* [📂 Estrutura do projeto](#-estrutura-do-projeto)
* [🗃️ Banco de dados](#️-banco-de-dados)
* [⚙️ Funcionamento técnico](#️-funcionamento-técnico)

---

## 📌 Sobre o projeto

O **teste_php_e_mysql_para_xml_json** é um projeto experimental voltado à integração entre PHP e MySQL, explorando diferentes formas de armazenamento e intercâmbio de informações.

A aplicação estabelece uma conexão com um banco de dados MySQL utilizando **PDO**, executa consultas SQL para recuperar registros e transforma os resultados em arquivos **XML** ou **JSON**.

A interface web utiliza **HTML**, **JavaScript** e **jQuery** para disponibilizar as operações por meio de botões que realizam requisições **AJAX** aos scripts PHP responsáveis pelo processamento.

O projeto também explora a manipulação do sistema de arquivos por meio das funções nativas do PHP, permitindo criar, excluir, sobrescrever, acrescentar informações e copiar arquivos.

A proposta central é demonstrar como informações armazenadas em um banco de dados podem ser extraídas e convertidas em diferentes formatos estruturados, facilitando sua utilização por outras aplicações e sistemas.

---

## ✨ Funcionalidades

* 🔌 **Conexão com MySQL:** estabelece conexão com o banco de dados utilizando PDO.
* 🔎 **Consulta SQL:** recupera registros armazenados na tabela `dados`.
* 📄 **Geração de XML:** transforma os registros consultados em um documento XML.
* `{ }` **Geração de JSON:** converte os registros do banco de dados para o formato JSON.
* ♻️ **Recriação de arquivos:** remove arquivos anteriores e gera novas versões com os dados consultados.
* ➕ **Inserção de informações em arquivos:** acrescenta registros aos arquivos existentes.
* 📥 **Cópia de arquivos:** disponibiliza uma rotina PHP para copiar os arquivos XML e JSON.
* ⚡ **Comunicação AJAX:** executa os scripts PHP por meio de requisições assíncronas.
* 📂 **Manipulação de arquivos:** utiliza recursos nativos do PHP para leitura, escrita, exclusão e criação de arquivos.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
| :--- | :--- |
| **PHP** | Processamento backend e manipulação de arquivos |
| **MySQL** | Armazenamento dos dados relacionais |
| **PDO** | Conexão e execução de consultas no banco de dados |
| **SQL** | Consulta e estruturação dos dados |
| **XML** | Representação estruturada das informações |
| **JSON** | Serialização dos registros em formato textual |
| **HTML5** | Construção da interface web |
| **JavaScript** | Implementação da interação com a aplicação |
| **jQuery 3.6.4** | Manipulação do DOM e requisições AJAX |
| **AJAX** | Comunicação assíncrona entre frontend e backend |

### Principais recursos utilizados

#### **PHP**
Responsável pelo processamento das requisições, comunicação com o banco de dados, conversão dos registros e manipulação dos arquivos.

#### **PDO (PHP Data Objects)**
Abstração utilizada para estabelecer conexões com bancos de dados e executar instruções SQL por meio de uma interface padronizada.

#### **MySQL**
Sistema gerenciador de banco de dados relacional utilizado para armazenar os registros que serão exportados.

#### **XML**
Formato de representação de dados estruturados por meio de elementos hierárquicos.

#### **JSON**
Formato leve de serialização de dados, amplamente utilizado na comunicação entre aplicações e serviços web.

#### **jQuery e AJAX**
Utilizados para enviar requisições aos scripts PHP sem precisar recarregar manualmente a página.

---

## 📂 Estrutura do projeto

A organização do projeto apresenta uma separação clara entre conexão, consulta, geração de arquivos e interface.

```text
teste_php_e_mysql_para_xml_json/
│
├── index.html                  # Interface web com botões e chamadas AJAX
│
├── conecta.php                 # Conexão centralizada com MySQL via PDO
├── consulta.php                # Consulta SELECT compartilhada da tabela dados
│
├── criar_json.php              # Gera/recria arquivo JSON com os dados do banco
├── criar_xml.php               # Gera/recria documento XML com os dados do banco
│
├── inserir_json.php            # Acrescenta registros ao arquivo teste.json
├── inserir_xml.php             # Acrescenta nós XML ao arquivo teste.xml
│
├── baixar_arquivos.php         # Gera cópias (_baixado) dos arquivos exportados
│
├── dados.sql                   # Script SQL de criação do banco, tabela e dados iniciais
│
├── arquivo.json                # Saída principal da exportação em JSON (gerado dinamicamente)
├── arquivo.xml                 # Saída principal da exportação em XML (gerado dinamicamente)
│
├── teste.json                  # Arquivo base para testes de inserção incremental em JSON
├── teste.xml                   # Arquivo base para testes de inserção incremental em XML
└── README.md                   # Documentação do repositório
```

### Descrição dos arquivos

| Arquivo | Responsabilidade |
| :--- | :--- |
| `index.html` | Interface web e implementação das requisições AJAX. |
| `conecta.php` | Estabelece a conexão com o banco de dados MySQL utilizando PDO. |
| `consulta.php` | Executa a consulta SQL e recupera os registros da tabela `dados`. |
| `criar_json.php` | Gera um arquivo JSON a partir dos dados consultados. |
| `criar_xml.php` | Gera um documento XML com os registros do banco. |
| `inserir_json.php` | Acrescenta representações JSON dos registros ao arquivo `teste.json`. |
| `inserir_xml.php` | Acrescenta elementos ao documento XML existente `teste.xml`. |
| `baixar_arquivos.php` | Copia os arquivos XML e JSON para arquivos com o sufixo `_baixado`. |
| `dados.sql` | Script de criação do banco de dados, tabela e registros de demonstração. |
| `arquivo.json` | Arquivo utilizado para armazenar os dados exportados em JSON. |
| `arquivo.xml` | Arquivo utilizado para armazenar os dados exportados em XML. |
| `teste.json` | Arquivo utilizado na operação de inserção de dados JSON. |
| `teste.xml` | Documento XML utilizado na operação de inserção de elementos. |

---

## 🗃️ Banco de dados

O projeto utiliza um banco de dados MySQL chamado `dados`, contendo uma tabela também denominada `dados`.

### Modelo de dados

**Tabela:** `dados`

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` | Identificador único do registro |
| `nome` | `VARCHAR(140)` | `NOT NULL` | Nome da pessoa |
| `user` | `VARCHAR(140)` | `NOT NULL` | Nome de usuário |
| `email` | `VARCHAR(140)` | `NOT NULL` | Endereço de e-mail |
| `senha` | `VARCHAR(255)` | `NOT NULL` | Campo destinado à senha |

### Script SQL

O arquivo `dados.sql` contém as instruções necessárias para preparar o ambiente de banco de dados.

```sql
CREATE DATABASE dados;

USE dados;

DROP TABLE IF EXISTS dados;

CREATE TABLE dados (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(140) NOT NULL,
    user VARCHAR(140) NOT NULL,
    email VARCHAR(140) NOT NULL,
    senha VARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
);
```

O script também disponibiliza registros iniciais para facilitar os testes da aplicação.

### Registros de demonstração

| ID | Nome | Usuário | E-mail |
| :---: | :--- | :--- | :--- |
| `1` | john doe | superjohn | teste@teste.com |
| `2` | ninguem | aaa | bbbb |

> **Nota:** As senhas dos registros de demonstração foram omitidas da tabela por segurança.

---

## ⚙️ Funcionamento técnico

O funcionamento da aplicação pode ser dividido em cinco etapas principais:

```text
[Interface HTML/jQuery] ──(AJAX)──▶ [Scripts PHP] ──(PDO)──▶ [MySQL (dados)]
                                         │
                        ┌────────────────┴────────────────┐
                        ▼                                 ▼
              [Exportação XML]                  [Exportação JSON]
        (arquivo.xml / teste.xml)         (arquivo.json / teste.json)
```

1. Estabelecimento da conexão com o MySQL.
2. Recuperação dos registros por meio de uma consulta SQL.
3. Conversão dos dados para XML ou JSON.
4. Gravação dos arquivos no sistema de arquivos.
5. Disponibilização de cópias dos documentos gerados.

### 1. Conexão com o banco de dados (PDO)

O arquivo `conecta.php` centraliza a conexão com o MySQL utilizando PDO.

```php
try {
    $conn = new PDO(
        'mysql:host=localhost;port=3306;dbname=dados',
        'root',
        ''
    );

    $conn->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

} catch (PDOException $e) {
    echo 'error: ' . $e->getMessage();
}
```

**Parâmetros da conexão:**

| Parâmetro | Configuração |
| :--- | :--- |
| **Host** | `localhost` |
| **Porta** | `3306` |
| **Banco de dados** | `dados` |
| **Usuário** | `root` |
A aplicação utiliza o modo PDO::ATTR_ERRMODE_EXCEPTION, permitindo que falhas relacionadas ao banco de dados sejam tratadas por meio de exceções.

2. Consulta dos registros (SELECT)

O arquivo consulta.php reutiliza a conexão definida em conecta.php e executa a consulta responsável por recuperar as informações.
```php
include('conecta.php');
$consulta = $conn->prepare(
'SELECT id,nome,user,email,senha FROM dados'
);
$consulta->execute();
$dados = $consulta->fetchAll(PDO::FETCH_ASSOC);
```
• O método prepare() prepara a instrução SQL, enquanto execute() realiza sua execução.
• O método fetchAll(PDO::FETCH_ASSOC) recupera todos os registros encontrados em um array associativo.
Essa estrutura permite acessar cada coluna pelo nome, facilitando o processamento posterior.
Exemplo de acesso:
php $linha['id']; $linha['nome']; $linha['user']; $linha['email']; $linha['senha']; 
O arquivo consulta.php funciona como uma camada compartilhada de recuperação dos dados, evitando repetir a mesma consulta nos diferentes scripts de exportação.
### 3. Geração de arquivos JSON

O arquivo `criar_json.php` é responsável por transformar os registros recuperados do banco em representações JSON.

Inicialmente, verifica se o arquivo já existe:

```php
if (file_exists('arquivo.json')) {
    unlink('arquivo.json');
}
```

Caso exista, o arquivo anterior é removido.

Em seguida, cada registro é organizado em um array associativo:

```php
$jas = array(
    "id" => $linha['id'],
    "nome" => $linha['nome'],
    "user" => $linha['user'],
    "email" => $linha['email'],
    "senha" => $linha['senha']
);
```

A função `json_encode()` realiza a conversão do array para uma representação JSON.

```php
$jason = json_encode($jas);

file_put_contents(
    "arquivo.json",
    $jason,
    FILE_APPEND
);
```

O processo é repetido para todos os registros recuperados.

**Fluxo da operação:**

1. Consultar os dados do MySQL.
2. Verificar a existência do arquivo JSON.
3. Excluir a versão anterior, caso exista.
4. Organizar os dados em arrays associativos.
5. Converter os registros utilizando `json_encode()`.
6. Gravar o conteúdo no arquivo.

### 4. Geração de arquivos XML

O arquivo `criar_xml.php` utiliza a classe `SimpleXMLElement` para construir um documento XML.

Inicialmente, verifica a existência do arquivo anterior e realiza sua exclusão.

```php
if (file_exists('arquivo.xml')) {
    unlink('arquivo.xml');
}
```

Em seguida, cria a estrutura principal do documento:

```php
$xml = new SimpleXMLElement('<Dados></Dados>');
```

Para cada registro recuperado do banco, são adicionados elementos XML:

```php
$xml->addChild('id', $linha['id']);
$xml->addChild('nome', $linha['nome']);
$xml->addChild('user', $linha['user']);
$xml->addChild('email', $linha['email']);
$xml->addChild('senha', $linha['senha']);
```

A função `addChild()` permite adicionar novos elementos ao documento.

Após a construção, o método `asXML()` transforma a estrutura em uma representação textual XML.

```php
$xmlString = $xml->asXML();
```

Por fim, o conteúdo é gravado no arquivo:

```php
file_put_contents(
    "arquivo.xml",
    $xmlString,
    FILE_APPEND
);
```

**Fluxo da operação:**

1. Recuperar os registros do banco.
2. Verificar se o XML já existe.
3. Excluir o documento anterior.
4. Criar o elemento raiz `Dados`.
5. Adicionar os campos de cada registro.
6. Converter a estrutura utilizando `asXML()`.
7. Gravar o documento no sistema de arquivos.

### 5. Inserção de informações em JSON

O arquivo `inserir_json.php` implementa uma estratégia diferente da geração tradicional.

Em vez de excluir o arquivo anterior, utiliza a flag `FILE_APPEND` para acrescentar conteúdo ao arquivo `teste.json`.

```php
include("consulta.php");

foreach ($dados as $linha) {

    $jass = array(
        "id" => $linha['id'],
        "nome" => $linha['nome'],
        "user" => $linha['user'],
        "email" => $linha['email'],
        "senha" => $linha['senha']
    );

    $jasson = json_encode($jass);

    file_put_contents(
        "teste.json",
        $jasson,
        FILE_APPEND
    );
}
```

O processo percorre os registros e acrescenta suas representações JSON ao arquivo existente.

Dessa maneira, o projeto demonstra a diferença entre sobrescrever um arquivo e acrescentar conteúdo ao final dele.

> **Observação técnica:** a implementação atual concatena objetos JSON sem separadores ou estrutura de array. Portanto, quando existem múltiplos registros, o resultado não representa um documento JSON válido. Essa operação pode ser aprimorada para manter uma coleção JSON corretamente estruturada.

### 6. Inserção de informações em XML

O arquivo `inserir_xml.php` utiliza a função `simplexml_load_file()` para carregar um documento XML existente.

```php
$bb = simplexml_load_file("teste.xml");
```

Depois, percorre os registros recuperados do MySQL e adiciona novos elementos ao documento.

```php
foreach ($dados as $linha) {

    $bb->addChild('id', $linha['id']);
    $bb->addChild('nome', $linha['nome']);
    $bb->addChild('user', $linha['user']);
    $bb->addChild('email', $linha['email']);
    $bb->addChild('senha', $linha['senha']);

    $xmlbb = $bb->asXML();
}
```

Ao final, o documento atualizado é gravado utilizando `file_put_contents()`.

```php
file_put_contents("teste.xml", $xmlbb);
```

Diferentemente da geração de XML do zero, essa funcionalidade depende da existência de um documento XML válido para realizar a operação.

### 7. Cópia dos arquivos gerados

O arquivo `baixar_arquivos.php` implementa uma rotina de leitura e cópia dos documentos XML e JSON.

```php
$xml = file_get_contents('arquivo.xml');

file_put_contents(
    'arquivo_baixado.xml',
    $xml
);

$json = file_get_contents('arquivo.json');

file_put_contents(
    'arquivo_baixado.json',
    $json
);
```

A função `file_get_contents()` realiza a leitura do conteúdo dos arquivos originais.

Já `file_put_contents()` grava esse conteúdo em novos arquivos.

Os arquivos resultantes são:

* `arquivo_baixado.xml`
* `arquivo_baixado.json`

> **Nota:** Essa funcionalidade representa uma operação de cópia de arquivos no próprio ambiente do servidor, não um download HTTP enviado diretamente ao navegador.

---

## 🌐 Interface web e AJAX

O arquivo `index.html` disponibiliza uma interface simples para acionar as operações implementadas em PHP.

A comunicação entre frontend e backend é realizada por meio do **jQuery AJAX**.

### Botões disponíveis

| Identificador | Operação |
| :---: | :--- |
| `#crj` | Gerar arquivo JSON |
| `#crx` | Gerar arquivo XML |
| `#inj` | Acrescentar dados ao JSON |
| `#inx` | Acrescentar dados ao XML |

O JavaScript utiliza eventos de clique para identificar a operação solicitada.

### Exemplo de requisição AJAX

```javascript
$(document).on("click", "#crj", function() {

    $.ajax({
        url: "criar_json.php",
        type: "POST",
        dataType: "html"

    }).done(function(resposta) {

        $("div").html(resposta);

    }).fail(function(jqXHR, textStatus) {

        console.log("Request failed: " + textStatus);

    }).always(function() {

        console.log("Foi");

    });

});
```

**Etapas de funcionamento:**

1. O usuário clica no botão correspondente.
2. O jQuery identifica o evento.
3. Uma requisição HTTP `POST` é enviada ao script PHP.
4. O PHP executa a operação solicitada.
5. O retorno é recebido pelo callback `done()`.
6. O callback `fail()` registra eventuais falhas da requisição.
7. O callback `always()` é executado independentemente do resultado.

O mesmo padrão é utilizado para as operações de geração e inserção em XML e JSON.

---

## 🚀 Como executar o projeto

### Pré-requisitos

Para executar a aplicação, é necessário possuir:

* PHP instalado e configurado.
* MySQL Server.
* Extensão PDO para PHP.
* Driver PDO MySQL (`pdo_mysql`).
* Extensão SimpleXML habilitada.
* Servidor web local, como Apache.
* Navegador atualizado.
* Acesso à internet para carregar o jQuery pelo CDN.

### 1. Clonar o repositório

```bash
git clone https://github.com/Raulnss/teste_php_e_mysql_para_xml_json.git
```

### 2. Acessar o diretório

```bash
cd teste_php_e_mysql_para_xml_json
```

### 3. Criar o banco de dados

Abra o MySQL Workbench ou outro cliente MySQL e execute o conteúdo do arquivo:

```text
dados.sql
```

Esse script criará o banco `dados`, a tabela correspondente e os registros utilizados nos testes.

### 4. Configurar a conexão

Abra o arquivo `conecta.php` e ajuste as informações de conexão conforme seu ambiente.

```php
$conn = new PDO(
    'mysql:host=localhost;port=3306;dbname=dados',
    'root',
    ''
);
```

Certifique-se de que o usuário possui permissão para acessar o banco de dados.

### 5. Configurar o servidor PHP

Inicie um servidor web ou utilize o servidor de desenvolvimento integrado do PHP.

Uma alternativa é executar:

```bash
php -S localhost:8000
```

O comando deve ser executado dentro da pasta do projeto.

### 6. Acessar a aplicação

Abra o navegador e acesse:

```text
http://localhost:8000
```

A interface será carregada e permitirá executar as operações disponíveis.

### 7. Testar as funcionalidades

Com o banco configurado, utilize os botões para gerar os arquivos XML e JSON e testar as operações de inserção.

> **Importante:** a rotina `baixar_arquivos.php` também pode ser acessada diretamente pelo navegador ou por uma requisição HTTP, desde que os arquivos originais já tenham sido gerados.
---

## 📊 Comparação entre XML e JSON

O projeto permite explorar dois formatos bastante utilizados para representação e intercâmbio de informações.

| Característica | XML | JSON |
| :--- | :--- | :--- |
| **Estrutura** | Elementos e atributos | Objetos e arrays |
| **Organização** | Hierárquica | Estruturada em pares chave-valor |
| **Legibilidade** | Verbosa | Geralmente mais compacto |
| **Utilização** | Integrações e documentos estruturados | APIs e comunicação entre aplicações |
| **PHP** | `SimpleXML` | `json_encode()` e `json_decode()` |

### Exemplo de representação XML

```xml
<?xml version="1.0"?>
<Dados>
    <id>1</id>
    <nome>john doe</nome>
    <user>superjohn</user>
    <email>teste@teste.com</email>
    <senha>12345678</senha>
</Dados>
```

### Exemplo de representação JSON

```json
{
    "id": 1,
    "nome": "john doe",
    "user": "superjohn",
    "email": "teste@teste.com",
    "senha": "12345678"
}
```

> **Nota:** Os exemplos representam conceitualmente um registro. A estrutura final dos arquivos depende da implementação de cada rotina de exportação.

---

## 🔐 Considerações de segurança

Como o projeto trabalha com dados pessoais e conexão com banco de dados, alguns cuidados são importantes:

* **Senhas:** o código exporta os valores da coluna `senha` diretamente para os arquivos. Em aplicações reais, senhas não devem ser armazenadas em texto puro nem exportadas desnecessariamente.
* **Credenciais:** evitar manter usuário e senha do MySQL diretamente no código-fonte.
* **Arquivos exportados:** XML e JSON podem conter informações sensíveis. Seu acesso deve ser controlado.
* **Permissões:** restringir as permissões de leitura e escrita dos diretórios utilizados.
* **Validação:** verificar a existência e integridade dos arquivos antes de realizar operações de leitura.
* **Tratamento de exceções:** implementar tratamento adequado para falhas de conexão, leitura, escrita e conversão.
* **Integridade dos documentos:** garantir que os arquivos gerados permaneçam válidos após operações de atualização.

---

## 📚 Conceitos de programação aplicados

O projeto permite demonstrar conhecimentos importantes de desenvolvimento backend e integração de sistemas:

* **Conexão com banco de dados:** utilização de PDO para comunicação com MySQL.
* **SQL:** execução de consultas para recuperação de registros.
* **Serialização:** conversão de dados estruturados para XML e JSON.
* **Manipulação de arquivos:** utilização de funções nativas do PHP.
* **Leitura e escrita:** utilização de `file_get_contents()` e `file_put_contents()`.
* **Verificação de existência:** utilização de `file_exists()`.
* **Exclusão de arquivos:** utilização de `unlink()`.
* **Manipulação de XML:** utilização de `SimpleXMLElement` e `simplexml_load_file()`.
* **Requisições AJAX:** comunicação assíncrona entre frontend e backend.
* **Programação orientada a eventos:** execução de funcionalidades por meio de eventos de clique.
* **Organização de código:** separação entre conexão, consulta e processamento dos arquivos.

---

## 🔧 Possíveis melhorias

O projeto apresenta uma base interessante para evoluir para uma ferramenta mais completa de exportação e integração de dados.

### Melhorias na geração de arquivos

* [ ] Organizar os registros JSON dentro de um array.
* [ ] Utilizar `JSON_PRETTY_PRINT` para melhorar a legibilidade dos arquivos.
* [ ] Utilizar `JSON_UNESCAPED_UNICODE` para preservar caracteres especiais.
* [ ] Criar uma estrutura XML com um elemento individual para cada registro.
* [ ] Implementar validação de arquivos XML antes de sua leitura.
* [ ] Garantir que a exportação gere documentos válidos mesmo quando não houver registros.
* [ ] Utilizar operações de escrita que evitem corrupção de arquivos durante atualizações.

### Melhorias na arquitetura

* [ ] Separar a camada de conexão da camada de persistência.
* [ ] Criar funções reutilizáveis para exportação XML e JSON.
* [ ] Implementar tratamento de exceções em todas as operações.
* [ ] Utilizar configurações externas para conexão com o banco.
* [ ] Padronizar os retornos dos scripts PHP.
* [ ] Implementar respostas HTTP apropriadas para sucesso e falha.

### Melhorias na interface

* [ ] Criar uma interface mais moderna utilizando CSS.
* [ ] Exibir mensagens de sucesso e erro diretamente na página.
* [ ] Implementar indicadores de carregamento durante as requisições AJAX.
* [ ] Disponibilizar links para download dos arquivos gerados.
* [ ] Adicionar visualização do conteúdo XML e JSON.
* [ ] Implementar seleção dos formatos de exportação.

---

## 🎯 Objetivo educacional

O principal objetivo deste projeto é demonstrar como realizar a integração entre PHP e MySQL para recuperar informações e convertê-las em diferentes formatos de representação de dados.

A implementação explora conceitos fundamentais de persistência, serialização, manipulação de arquivos e comunicação assíncrona, permitindo compreender como aplicações podem gerar documentos estruturados a partir de informações armazenadas em bancos de dados relacionais.

O projeto também proporciona uma introdução prática aos formatos XML e JSON, suas características e suas aplicações em cenários de integração entre sistemas.

---

## 👨‍💻 Autor

**Raul Nunes Santos de Sousa**

* **GitHub:** [@Raulnss](https://github.com)
* **Repositório:** [teste_php_e_mysql_para_xml_json](https://github.com)

---

<p align="center">
  Desenvolvido com PHP, MySQL, XML e JSON.
</p>

| **Senha** | Vazia |

