# Binding Inputs

O **Binding Inputs** permite vincular propriedades de um input aos valores armazenados no `formData` do FormBlocks.

Com esse recurso, um input pode utilizar informações preenchidas por outro input para definir dinamicamente suas propriedades, sem precisar implementar essa comunicação manualmente no componente que consome o formulário.

O binding é unidirecional: o valor é obtido do `formData` e aplicado à propriedade configurada no input de destino.

## 1. Estrutura básica

Para utilizar o recurso, adicione a propriedade `biProps` à configuração do input.

```js
{
  label: 'Input 2',
  component: 'componenteB',
  biProps: {
    value: 'modelA',
  },
}
```

A propriedade `biProps` recebe um objeto no qual:

- A chave representa a propriedade do componente que receberá o valor.
- O valor representa o caminho da propriedade correspondente no `formData`.

Considere o seguinte exemplo:

```js
{
  label: 'Input 1',
  model: 'modelA',
  component: 'componenteA',
},
{
  label: 'Input 2',
  component: 'componenteB',
  biProps: {
    value: 'modelA',
  },
}
```

Quando o `Input 1` atualizar seu valor, o `Input 2` receberá esse mesmo valor na propriedade `value`.

O resultado será equivalente a:

```js
formData.value.modelA = 'car'

// Input 2 recebe:
{
  value: 'car',
}
```

**Importante:** o binding não altera o `formData` do input de destino. Ele apenas resolve uma propriedade da configuração do componente.

## 2. Múltiplos bindings

É possível vincular várias propriedades de um mesmo componente simultaneamente.

```js
{
  label: 'Input 2',
  component: 'componenteB',
  biProps: {
    value: 'modelA',
    disabled: 'modelB',
    placeholder: 'modelC',
  },
}
```

Nesse exemplo:

| Propriedade do componente | Origem no formData |
|---|---|
| `value` | `modelA` |
| `disabled` | `modelB` |
| `placeholder` | `modelC` |

Cada propriedade é resolvida independentemente.

## 3. Transformação de valores com getApply

Além de receber diretamente o valor do `formData`, é possível aplicar uma transformação antes de atribuí-lo à propriedade de destino.

Para isso, utilize um objeto com duas propriedades:

- `from`: caminho do valor de origem no `formData`.
- `getApply`: função responsável por transformar o valor recebido.

### Exemplo: converter um valor para boolean

```js
{
  label: 'Input 1',
  model: 'radio3',
  component: 'radio',
},
{
  label: 'Input 2',
  component: 'componenteB',
  biProps: {
    disabled: {
      from: 'radio3',
      getApply: value => !!value,
    },
  },
}
```

Nesse caso, o valor de `radio3` será convertido para boolean antes de chegar à propriedade `disabled`.

| Valor de origem | Resultado de getApply |
|---|---|
| `'car'` | `true` |
| `2` | `true` |
| `''` | `false` |
| `0` | `false` |
| `null` | `false` |
| `undefined` | `false` |

### Exemplo: transformação numérica

```js
{
  label: 'Input 2',
  component: 'slider',
  biProps: {
    min: {
      from: 'age',
      getApply: value => value + 3,
    },
  },
}
```

Se `formData.age` for `18`, o componente receberá `21` na propriedade `min`.

### Exemplo: transformação com acesso ao valor original

Também é possível utilizar o valor recebido para executar condições mais elaboradas:

```js
{
  label: 'Input 2',
  component: 'componenteB',
  biProps: {
    disabled: {
      from: 'age',
      getApply: value => value < 18,
    },
  },
}
```

O componente será desabilitado quando a idade for inferior a 18.

## 4. Caminhos aninhados

O Binding Inputs permite acessar propriedades aninhadas do `formData` utilizando caminhos separados por pontos (`.`).

Considere:

```js
const formData = {
  user: {
    name: 'Marcos',
    age: 25,
  },
  settings: {
    readonly: false,
  },
}
```

Configuração:

```js
{
  label: 'Input 2',
  component: 'componenteB',
  biProps: {
    value: 'user.name',
    disabled: 'settings.readonly',
  },
}
```

O resultado será:

```js
{
  value: 'Marcos',
  disabled: false,
}
```

O acesso também funciona com arrays, utilizando o índice do elemento no caminho.

```js
const formData = {
  contacts: [
    {
      type: 'phone',
      value: '99999-9999',
    },
  ],
}
```

Para acessar o valor do primeiro contato:

```js
biProps: {
  value: 'contacts.0.value',
}
```

Resultado:

```js
'99999-9999'
```

## 5. Binding dentro de Repeaters

O Binding Inputs também funciona dentro da estrutura de Repeaters do FormBlocks.

Nesse contexto, o renderer recebe o caminho da instância atual e utiliza esse caminho como prefixo para localizar os valores no `formData` completo.

Por exemplo, considere:

```js
const formData = {
  contacts: [
    {
      type: 'phone',
      value: '99999-9999',
      radio3: 'car',
    },
    {
      type: 'email',
      value: 'marcos@email.com',
      radio3: '',
    },
  ],
}
```

Configuração de um input dentro do Repeater:

```js
{
  label: 'Teste Binding',
  component: 'componenteB',
  biProps: {
    'data-teste': {
      from: 'radio3',
      getApply: value => !!value,
    },
  },
}
```

Quando o input for renderizado na primeira linha, o caminho resolvido será:

```js
contacts.0.radio3
```

Na segunda linha:

```js
contacts.1.radio3
```

Os resultados serão:

| Linha | Valor de origem | Resultado |
|---|---|---|
| 1 | `'car'` | `true` |
| 2 | `''` | `false` |

Isso permite que cada instância do Repeater tenha bindings independentes, sem precisar definir caminhos manualmente para cada linha.

## 6. Regras de funcionamento

Atualmente, o Binding Inputs segue estas regras:

1. **Origem:** os valores são obtidos do `formData`.
2. **Destino:** as propriedades são aplicadas em `iProps` do input.
3. **Reatividade:** a resolução acontece durante a criação/renderização do VNode, permitindo acompanhar alterações reativas no `formData`.
4. **Múltiplas propriedades:** um mesmo input pode possuir quantos bindings forem necessários.
5. **Transformação:** `getApply` é executado quando a configuração de origem é um objeto.
6. **Caminhos:** são aceitos caminhos com propriedades aninhadas e índices de arrays.
7. **Repeaters:** o caminho da instância atual é utilizado como prefixo para localizar os valores.
8. **Imutabilidade:** a resolução cria uma nova configuração do input, sem alterar diretamente sua configuração original.

## 7. Referência da API

### biProps

Objeto responsável por declarar os bindings.

```js
biProps: {
  propriedadeDestino: 'caminho.no.formData',
}
```

### from

Define o caminho de origem do valor no `formData`.

```js
biProps: {
  value: {
    from: 'user.name',
  },
}
```

### getApply

Função opcional que transforma o valor obtido antes de aplicá-lo ao componente.

```js
biProps: {
  disabled: {
    from: 'user.age',
    getApply: age => age < 18,
  },
}
```

### Exemplo completo

```js
const groupBase = defineGroupBase([
  {
    title: 'Binding Inputs',
    forms: [
      {
        label: 'Nome',
        model: 'name',
        component: 'input',
      },
      {
        label: 'Idade',
        model: 'age',
        component: 'input',
        iProps: {
          type: 'number',
        },
      },
      {
        label: 'Nome vinculado',
        component: 'input',
        biProps: {
          value: 'name',
        },
      },
      {
        label: 'Maior de idade',
        component: 'checkbox',
        biProps: {
          disabled: {
            from: 'age',
            getApply: value => Number(value) < 18,
          },
        },
      },
    ],
  },
])
```

Com essa estrutura, o FormBlocks consegue estabelecer relações entre inputs diretamente pelo arquivo de configurações, mantendo a lógica de comunicação dentro do próprio renderer.
**OBS.:** Atualmente ainda não é possível usar binds via DSL.