# Análise técnica para foguetes nível 4 OBAFOG

<div align="center">

**Trabalho de Conclusão de Curso — IFMS**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=323330)](https://developer.mozilla.org/docs/Web/JavaScript)
[![IFMS](https://img.shields.io/badge/IFMS-Mato_Grosso_do_Sul-2F9E41)](https://www.ifms.edu.br/)

</div>

Repositório do Trabalho de Conclusão de Curso **“Análise técnica para o alto desempenho em foguetes nível 4 OBAFOG”**, desenvolvido por estudantes do Instituto Federal de Educação, Ciência e Tecnologia de Mato Grosso do Sul (IFMS).

O projeto apresenta uma análise teórica e experimental dos fatores que influenciam o desempenho de foguetes de garrafa PET e disponibiliza calculadoras interativas para apoiar novos testes e equipes da modalidade experimental OBAFOG.

---

## Conteúdo do projeto

Este trabalho reúne:

- fundamentos de propulsão química e reação entre vinagre e bicarbonato de sódio;
- aplicação das leis de Newton e da conservação do momento linear;
- análise da estabilidade aerodinâmica e da margem estática;
- estudo de arrasto, ogiva, saia aerodinâmica e aletas;
- resultados de ensaios de pressurização;
- configuração experimental da base de lançamento;
- materiais e especificações utilizadas pela equipe APEX;
- referências acadêmicas relacionadas ao tema.

## Recursos da página

- navegação por capítulos e sumário responsivo;
- conteúdo acadêmico organizado em seções;
- botão para imprimir ou salvar o artigo em PDF;
- painel interativo para estimar a pressão interna;
- calculadora de margem estática;
- régua visual da posição relativa entre CP e CG;
- tabela expansível com os materiais da base de lançamento;
- gráficos, tabelas e estilos preparados para leitura acadêmica.

## Calculadoras interativas

### Estimativa de pressão interna

Permite explorar uma estimativa empírica baseada nos dados do TCC considerando:

- garrafa PET de 1,5 L;
- vinagre a 4% de ácido acético;
- volume de vinagre;
- massa de bicarbonato;
- temperatura do vinagre.

A ferramenta também destaca condições de pressão elevadas e indica o reagente limitante.

### Margem estática

Calcula a margem estática por meio da relação:

```text
ME = (CP - CG) / D
```

Onde:

- `CP` é o centro de pressão;
- `CG` é o centro de gravidade;
- `D` é o maior diâmetro do foguete.

## Equipe

| Função | Integrante |
| --- | --- |
| Autor | João Pedro Pinha de Medeiros |
| Autor | Luís Gustavo Silva Fortunato |
| Autor | Eduardo Kalven da Silva Lino |
| Orientador | Prof. Ronivan Souza da Silva Suttini |

Instituição: **Instituto Federal de Educação, Ciência e Tecnologia de Mato Grosso do Sul — IFMS**

## Visualizar localmente

O projeto não exige instalação de dependências ou framework. Basta abrir o arquivo principal no navegador:

```bash
# A partir da raiz do repositório
python3 -m http.server 8000
```

Em seguida, acesse:

```text
http://localhost:8000
```

Também é possível abrir diretamente o arquivo [index.html](./index.html).

## Estrutura do repositório

```text
.
├── index.html    # Página completa do TCC e scripts interativos
└── README.md     # Documentação do projeto
```

## Tecnologias utilizadas

- HTML5;
- CSS3;
- JavaScript puro;
- Google Fonts;
- Canvas/SVG para recursos visuais.

Não são utilizados frameworks ou dependências externas em tempo de execução além das fontes tipográficas.

## Segurança

Os experimentos descritos envolvem pressão interna e lançamento de objetos. Execute testes somente em ambiente controlado, com proteção ocular e por pessoas devidamente orientadas.

> Garrafas PET podem falhar sem aviso. Evite pressões superiores às admitidas pelo equipamento e mantenha distância segura durante a pressurização e o acionamento.

## Resultado registrado

A configuração da equipe APEX descrita no trabalho atingiu o alcance prático de **438,3 metros**.
