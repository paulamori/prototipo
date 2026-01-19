# Protótipo de site para arrecadação de alimentos
## Objetivo
Esse protótipo foi construído para representar o conceito esperado para o site de Arrecadação de Alimentos, 
desenvolvido durante a disciplina de Trabalho de Extensão: Desenvolvimento Front-End.
## Fluxo de navegação
A partir da Barra de Navegação, é possível acessar as páginas "Home, Campanhas, Instituições e Como Doar". 
Além disso, é possível ainda acessar diretamente a página de "Campanhas" pelo botão amarelo disponível na página Home. 
O gráfico abaixo visa ilustarr o processo de navegação.

``` mermaid
flowchart TD
    Header["Header (Home, Instituições, Campanhas, Como Doar)"]

    Home[Home]
    Instituicoes[Instituições]
    Campanhas[Campanhas]
    ComoDoar[Como Doar]

    Header --> Home
    Header --> Instituicoes
    Header --> Campanhas
    Header --> ComoDoar

    Home -->|Botão em destaque| Campanhas

    %% Estilos dos nós
    classDef headerStyle fill:#2F80ED,color:#ffffff,stroke:#1C5DB6,stroke-width:2px
    classDef pageStyle fill:#F2F2F2,color:#333333,stroke:#BDBDBD,stroke-width:1.5px

    class Header headerStyle
    class Home,Instituicoes,Campanhas,ComoDoar pageStyle

    %% Estilo da aresta (botão)
    linkStyle 4 stroke:#EB5757,stroke-width:3px

```

### Desenvolvido por:
Alice Alves, Ester Araújo, Iasmin Pedrosa e Paula Amorim
