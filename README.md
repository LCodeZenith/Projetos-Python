# Projetos Python 🐍

Dois projetos em Python feitos como estudo: um **buscador de informações sobre carros** e um **programa de criptografia com a cifra de César**. Os dois rodam só com o Python, sem instalar nada.

## Projetos

| Projeto | O que faz | Arquivo |
|---|---|---|
| [🚗 AutoScan](#-autoscan) | Pesquisa um carro e mostra seus pontos positivos e negativos | `autoscan.py` |
| [🔐 Cifra de César](#-cifra-de-césar) | Criptografa e descriptografa textos com a cifra de César | `cifra_de_cesar.py` |

## Requisitos

- Python 3.8 ou superior

Clone o repositório para usar qualquer um dos projetos:

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO
```

---

## 🚗 AutoScan

**Pesquise qualquer carro e descubra seus pontos positivos e negativos em segundos.**

O AutoScan recebe o nome de um carro, encontra o modelo correspondente em um banco de dados próprio e mostra uma análise com os pontos fortes e fracos dele. A busca tolera erros de digitação, letras maiúsculas e minúsculas e acentos, então "civic", "CIVIC" e "civíc" levam ao mesmo resultado.

### Como funciona

1. **Normalização:** o texto digitado é limpo com `unicodedata` (remove acentos) e `re` (remove símbolos e espaços extras) e convertido para minúsculas.
2. **Busca aproximada:** o `difflib` compara o texto normalizado com os nomes do banco de dados e encontra o modelo mais parecido.
3. **Resposta:** o programa pega as informações do carro encontrado e mostra os pontos positivos e negativos.

### Tecnologias

Tudo vem da biblioteca padrão do Python.

| Biblioteca | Para que serve |
|---|---|
| `difflib` | Encontrar o carro mais parecido com o que foi digitado |
| `re` | Limpar e padronizar o texto da busca |
| `unicodedata` | Remover acentos e normalizar caracteres |

### Como usar

```bash
python autoscan.py
```

Digite o nome do carro quando o programa pedir e leia o resultado.

> O exemplo abaixo é ilustrativo. Troque pela saída real do seu programa.

```
Digite o nome do carro: civic

Carro encontrado: Honda Civic

✅ Pontos positivos
  - ...

❌ Pontos negativos
  - ...
```

### Banco de dados

Os carros ficam em uma grande lista Python dentro do próprio código, onde cada item representa um modelo com seus pontos positivos e negativos. Para adicionar um carro novo, basta incluir mais um item na lista seguindo o formato dos outros.

### Limitações

- O programa só conhece os carros que estão no banco de dados.
- As informações são resumos gerais e não substituem teste drive, revisão mecânica ou pesquisa de preço e manutenção.

---

## 🔐 Cifra de César

**Criptografe e descriptografe mensagens com uma das cifras mais antigas da história.**

Este programa implementa a cifra de César, usada pelo imperador romano Júlio César para proteger mensagens. Cada letra do texto é deslocada um número fixo de posições no alfabeto, e o mesmo número serve para desfazer o processo.

### Como funciona

Com deslocamento (chave) **3**, cada letra avança três posições:

```
Alfabeto original:  A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
Alfabeto cifrado:   D E F G H I J K L M N O P Q R S T U V W X Y Z A B C
```

Exemplo:

```
Texto original:  HELLO
Chave:           3
Texto cifrado:   KHOOR
```

Para descriptografar, o deslocamento é aplicado no sentido contrário, ou seja, usa-se a mesma chave para voltar ao texto original. Quando a letra passa do final do alfabeto, a contagem recomeça do `A`.

### Como usar

```bash
python cifra_de_cesar.py
```

Escolha entre criptografar ou descriptografar, informe o texto e a chave, e o programa mostra o resultado.

### Segurança

A cifra de César é ótima para aprender os fundamentos da criptografia, mas **não é segura**. Existem apenas 25 chaves possíveis, então qualquer mensagem pode ser quebrada testando todas elas (ataque de força bruta). Não use para proteger informações reais.

### Ideias para o futuro

- Quebrar a cifra automaticamente testando todas as chaves
- Suporte a letras acentuadas e símbolos
- Cifrar e decifrar arquivos de texto
- Evoluir para a cifra de Vigenère

---

## Estrutura do repositório

```
.
├── autoscan.py
├── cifra_de_cesar.py
└── README.md
```

## Autor

Feito por **SEU NOME**, como projetos de estudo em Python.

[GitHub](https://github.com/SEU-USUARIO)
