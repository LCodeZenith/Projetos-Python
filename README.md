# AutoScan 🚗

**Pesquise qualquer carro e descubra seus pontos positivos e negativos em segundos.**

AutoScan é um programa em Python que recebe o nome de um carro, encontra o modelo correspondente em um banco de dados próprio e mostra uma análise com os pontos fortes e fracos dele. A busca tolera erros de digitação, letras maiúsculas e minúsculas e acentos, então "civic", "CIVIC" e "civíc" levam ao mesmo resultado.

---

## Sobre o projeto

Escolher um carro dá trabalho: é preciso ler vários sites, comparar opiniões e separar o que é vantagem do que é problema. O AutoScan resume isso. Você digita o nome do carro e ele responde com um relatório direto, dividido em **pontos positivos** e **pontos negativos**.

O projeto foi feito do zero, sem frameworks e sem dependências externas. Todo o processamento de dados roda sobre um banco de dados escrito como uma grande lista em Python.

## Como funciona

1. **Normalização:** o texto digitado é limpo com `unicodedata` (remove acentos) e `re` (remove símbolos e espaços extras) e convertido para minúsculas.
2. **Busca aproximada:** o `difflib` compara o texto normalizado com os nomes do banco de dados e encontra o modelo mais parecido, mesmo com erros de digitação.
3. **Resposta:** o programa pega as informações do carro encontrado e mostra os pontos positivos e negativos.

## Tecnologias

Tudo é da biblioteca padrão do Python, então não é preciso instalar nada além do próprio Python.

| Biblioteca | Para que serve |
|---|---|
| `difflib` | Encontrar o carro mais parecido com o que foi digitado |
| `re` | Limpar e padronizar o texto da busca |
| `unicodedata` | Remover acentos e normalizar caracteres |

## Requisitos

- Python 3.8 ou superior

## Como usar

1. Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/autoscan.git
cd autoscan
```

2. Execute o programa:

```bash
python autoscan.py
```

3. Digite o nome do carro quando o programa pedir e leia o resultado.

## Exemplo de uso

> O exemplo abaixo é ilustrativo. Troque pelo carro e pela saída reais do seu programa.

```
Digite o nome do carro: civic

Carro encontrado: Honda Civic

✅ Pontos positivos
  - ...
  - ...

❌ Pontos negativos
  - ...
  - ...
```

## Banco de dados

Os carros ficam em uma lista Python dentro do próprio código, onde cada item representa um modelo com seus pontos positivos e negativos. Para adicionar um carro novo, basta incluir mais um item na lista seguindo o mesmo formato dos outros.

## Limitações

- O programa só conhece os carros que estão no banco de dados.
- As informações são resumos gerais e não substituem teste drive, revisão mecânica ou pesquisa de preço e manutenção.
- Como a lista vive dentro do código, atualizar os dados exige editar o arquivo.

## Ideias para o futuro

- Mover o banco de dados para um arquivo JSON ou SQLite
- Comparar dois carros lado a lado
- Filtrar por faixa de preço, tipo de carro ou ano
- Criar uma interface gráfica ou versão web

## Autor

Feito por **SEU NOME**, como projeto de estudo em Python.

[GitHub](https://github.com/SEU-USUARIO)
