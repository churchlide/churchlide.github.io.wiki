O editor de slides é bem simples e funciona com algumas convenções:

# Separar slides

Apara separar um slide do outro, basta fazer a separação por linhas:

![slide-editor](https://user-images.githubusercontent.com/17691875/190727527-0aac291b-6d8a-4e21-8e9b-40df1d3bb21c.gif)

# Formatação

Ao criar slides com hinos, é comum conter partes que se repetem como "bis", "2x", "3x", etc.., ou partes destacadas. Para adicionar essa formatação basta clicar nos botões que correspondem à repetição, contendo opcionalmente o texto a ser formatado:

![slide-editor-buttons](https://user-images.githubusercontent.com/17691875/190729389-23b1490c-81a9-4b40-8517-a4c2560a80d8.gif)

O mesmo comportamento acontece para todos os outros botões.

# Avançado

Se você tem familiaridade com HTML e CSS, esse campo de edição aceita tags HTML bem como estilos em CSS.

## Classes de bloco

É possível formatar um bloco de texto da seguinte forma

```html
<blockquote class="chave-2x">estrofe com
várias linhas
a se repetir
</blockquote>
```

resultando no seguinte:

![image](https://user-images.githubusercontent.com/17691875/190731172-f6ac0dc1-3452-433e-b962-96780bb2850f.png)

as seguites classes de bloco também são aceitas:

- `chave-bis`
- `chave-bis-no-final`
- `chave-2x`, `chave-3x`, `chave-4x`, `chave-5x`, `chave-6x`

## Partes de um texto

Também é possível formatar pedaços de um texto da seguinte forma:

```html
Esse é um texto com um <font color="yellow"><i>pedaço</i></font> diferente
```

resultando no seguinte:

![image](https://user-images.githubusercontent.com/17691875/190730897-2833b1ce-4120-4fa3-9c36-fb07524346bd.png)
