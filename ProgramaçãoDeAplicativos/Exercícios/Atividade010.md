# Atividade prática — Construindo meu primeiro portal com CSS

## 1. Objetivo

Nesta atividade, você deverá desenvolver uma página web utilizando os conhecimentos de HTML e os seletores CSS estudados em sala.

O objetivo é compreender como os elementos HTML podem ser selecionados e estilizados por meio do CSS, aplicando os conceitos na construção de uma página real.

Você deverá escrever seu próprio código, testar os estilos no navegador, identificar possíveis erros e realizar as correções necessárias.

**Atenção:** o objetivo não é apenas produzir uma página visualmente bonita, mas demonstrar que você compreende o código que escreveu.

## 2. O projeto

Imagine que você foi contratado para desenvolver a página inicial de uma escola de tecnologia chamada **SENAI — Serviço Nacional de Aprendizagem Industrial**.

A instituição oferece cursos de programação e deseja apresentar suas informações em uma página simples, organizada e visualmente agradável.

Sua missão é construir essa página utilizando HTML e CSS.

## 3. Etapa 1 — Preparando o ambiente

Crie uma pasta chamada:

`ATV010`

Dentro dela, crie os seguintes arquivos:

- `index.html`
- `css/style.css`
- `img/`

No arquivo HTML, configure a estrutura básica de um documento HTML5 e faça a ligação com o arquivo CSS externo.

## 4. Etapa 2 — Construindo a estrutura HTML

Sua página deverá apresentar as seguintes seções:

### 4.1. Cabeçalho

O cabeçalho deverá conter:

- Nome da instituição: **SENAI**.
- Um menu de navegação com os seguintes links:
  - Início;
  - Cursos;
  - Sobre;
  - Contato.

### 4.2. Apresentação principal

Crie uma seção de apresentação contendo:

- Um título: **Transforme seu futuro com tecnologia**.
- Um parágrafo apresentando a escola e sua proposta de ensino.
- Um botão ou link com o texto: **Conheça nossos cursos**.

### 4.3. Seção de cursos

Apresente três cursos oferecidos pela instituição:

**Curso 1 — Desenvolvimento Web**

Aprenda a construir sites e aplicações utilizando HTML, CSS, JavaScript e tecnologias modernas.

**Curso 2 — Banco de Dados**

Aprenda a organizar, armazenar e consultar informações utilizando bancos de dados relacionais e SQL.

**Curso 3 — Programação em C**

Desenvolva sua lógica de programação e aprenda a criar aplicações utilizando a linguagem C.

Cada curso deverá apresentar um título e uma descrição.

### 4.4. Seção de avisos

Crie uma seção chamada **Avisos importantes**.

Ela deverá apresentar dois avisos:

- **Inscrições abertas:** estão abertas as inscrições para novas turmas de programação.
- **Novas turmas:** em breve serão divulgadas as datas dos próximos cursos.

### 4.5. Rodapé

O rodapé deverá apresentar:

- Nome da instituição.
- Texto: Desenvolvido por [seu nome].
- Ano atual.

**Orientação:** utilize elementos semânticos HTML, como `header`, `nav`, `main`, `section`, `article` e `footer`, quando apropriado.

## 5. Etapa 3 — Aplicando os seletores CSS

Agora que a estrutura HTML está pronta, você deverá utilizar os seletores CSS estudados durante as aulas.

Todas as regras deverão ser escritas no arquivo `style.css`.

### Desafio 1 — Seletor universal (`*`)

Utilize o seletor universal para remover as margens e os espaçamentos padrão dos elementos da página.

Consulte suas anotações para compreender a finalidade desse seletor.

### Desafio 2 — Seletores de elementos

Utilize seletores de elementos para definir estilos gerais para:

- `body`;
- `header`;
- `footer`;
- `p`.

Cada seletor deverá receber pelo menos uma propriedade CSS.

### Desafio 3 — Seletores de classe (`.`)

Crie pelo menos quatro classes diferentes para estilizar partes da página.

Você poderá utilizar nomes como:

- `.container`;
- `.titulo-principal`;
- `.curso`;
- `.aviso`.

Aplique as classes diretamente nos elementos HTML correspondentes.

### Desafio 4 — Reutilização de classes

Aplique a mesma classe nos três cursos apresentados na página.

Os três elementos deverão apresentar o mesmo padrão visual, sem que você precise escrever três regras CSS diferentes.

### Desafio 5 — Múltiplas classes

Escolha pelo menos dois elementos da página e aplique duas classes em cada um.

Uma classe deverá representar o estilo geral do elemento, enquanto a outra poderá representar uma característica específica.

Depois, crie as regras CSS correspondentes.

### Desafio 6 — Seletor de ID (`#`)

Crie um ID para identificar a seção principal de apresentação da página.

Utilize esse ID para aplicar uma regra CSS específica.

Lembre-se: um ID deve identificar um único elemento dentro do documento HTML.

### Desafio 7 — Seletores agrupados

Utilize seletores agrupados para aplicar a mesma formatação a dois ou mais títulos.

Exemplo:

```css
h1, h2, h3 {
    font-family: Arial, sans-serif;
}
```

## 6. Etapa 4 — Personalizando a página

Agora que os seletores estão funcionando, personalize sua página.

Você deverá escolher:

- Uma cor principal;
- Uma cor secundária;
- Uma cor para o fundo;
- Uma fonte para os textos;
- Uma fonte ou estilo de destaque para os títulos.

A página deverá apresentar uma identidade visual coerente.

Não existe uma única combinação correta. O importante é que suas escolhas façam sentido e que você consiga explicar como aplicou os estilos.

**Importante:** nesta atividade, concentre-se nos seletores CSS estudados. Não é necessário utilizar Flexbox, Grid, animações ou recursos avançados que ainda não foram trabalhados em aula.

## 7. Etapa 5 — Demonstração individual

Ao finalizar, você deverá apresentar sua página ao professor e responder às seguintes perguntas:

1. Qual é a diferença entre um seletor de classe e um seletor de ID?
2. Por que utilizamos classes para estilizar elementos que possuem o mesmo padrão visual?
3. O que acontece quando utilizamos duas classes no mesmo elemento?
4. Qual é a diferença entre `.curso, .aviso` e `.curso .aviso`?
5. Qual seletor possui maior especificidade: `p` ou `.texto`?
6. Por que devemos evitar utilizar IDs para estilizações que serão repetidas em vários elementos?

**Importante:** não basta apresentar uma página visualmente bonita. Você deverá demonstrar que compreende o código que escreveu.

## 9. Entrega da atividade

Você deverá entregar: Tudo via GitHub

A apresentação e a demonstração do funcionamento do código serão realizadas individualmente em sala de aula.