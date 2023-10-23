# A sintaxe básica do Markdown

isto vai fazer um titulo de nível 1...

## Titulo de nível 2

usando dois # criamos um titulo de nível 2

### Titulo de nível 3

até um máximo de nível 6 (utilizando ######)

## Parágrafos

um linha
outra linha
uma terceira linha

uma quarta linha, separada com uma linha em branco das anteriores

## Listas

As listas são criadas utilizando +, -, *

* item 1
* item 2
+ item 3
+ item 4
- item 5





Na pratica utilizam-se símbulos diferentes par  níveis diferente
* item 1
  + subitem 1.1
  + subitem 1.2
    - subsubitem 1.2.1
  + subitem 1.3
* item 2


### Listas numeradas

1. batatas
2. cebolas
3. alfaces

1. polvo
1. choco
1. lulas

para criar subnivel

1. item 1
   1. item 1.1
   2. item 1.1
2. item 2


## Realces

_itálico_ pode ser obtido metendo a palavra/frase pretendida entre um _ no inicio e outro _ no fim, utilizando um * no inicio e outro * no fim. _isto é itálico_, *e isto também*

**negrito** isto aparece a **negrito** porque está com dois ** no inicio e outros dois ** no fim

~~texto rasurado~~ está rasurado porque tem dois ~~ no inicio e outros dois ~~ no fim

``texto de espaçamento fixo`` consegue-se metendo dois `` no inicio e dois `` no fim

## Links

Para criar links

* Link para um site: [Github](https://github.com)
* Link para uma seção na mesma página: [voltar para o inicio](#a-sintaxe-básica-do-markdown)
* Link para um ficheiro no repositório: [README](../blob/main/README.md)
* Link para outra página do wiki: [Sintaxe Extendida](./Sintaxe-Extendida)

Utilizando links de referencia:

[github]:http://github.com
[google]:http://google.com
[ualg]:http://ualg.pt

Podem utilizar o [site da Google][google] para obter informação sobre a [Ualg][ualg] e o [github]

## Imagens

Inserir uma imagem é como um link, mas procedido de um ponto de exclamação !

![ualg](https://www.uece.br/ecint/wp-content/uploads/sites/67/2017/05/universidade-do-algarve-600x599.jpg)

## Código

Para inserir código numa linha mete-se o código entre `print("Hello World")` ...

Para inserir blocos de código mete-se entre ``` (três)

```python
if __name__ == '__main__':
    print("Hello World!")
```


## Citações de texto

para "citar" um texto deve-se iniciar a linha com >

> era uma vez...
> uma turma TI
> que queria um intervalo
>
> deixei uma linha em branco
> antes desta

---

![image](https://github.com/GJPCG/wiki/assets/148102550/c29b5a10-1209-456f-929f-16bbd484ae19)
