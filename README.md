# Workout Plan

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Python](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue)

![example](./Images/background.png)

Ferramenta pessoal para organização de treinos, exercícios, guias em PDF e acompanhamento nutricional.

## ⚠️ Observações Importantes

- Não sou professor de educação física, médico ou profissional da área; trata-se apenas de uma coleção pessoal de recursos arquivados e organizados para uso próprio.

## Funcionalidades Existentes

- **Guia de Treinos Web (`index.html`, `poster.html`):** visualização de exercícios e rotinas renderizados dinamicamente via `exercise_list.js` e `exercise_render.js`.
- **Servidor Local para Celular (`server.py`):** servidor HTTP Python na porta `8051` que exibe automaticamente o IP local da rede para acesso direto pelo smartphone.
- **Referência Nutricional (`alimentos_macros.xlsx`):** planilha de macronutrientes (fonte: [USDA FoodData Central](https://fdc.nal.usda.gov/download-datasets)).

## Estrutura do Repositório

```text
WorkOut_Plan/
├── index.html              # Página principal de treinos
├── poster.html             # Visualização em formato pôster/guia
├── exercise_list.js        # Base de dados de exercícios
├── exercise_render.js      # Lógica de renderização dinâmica
├── styles.css              # Estilos da interface
├── server.py               # Servidor HTTP local (porta 8051)
├── alimentos_macros.xlsx   # Planilha de macros e nutrição
├── Images/                 # Imagens de referência dos exercícios
└── PDFs/                   # Materiais em PDF
```

## Execução Local

```bash
python3 server.py
```

Após iniciar, acesse `http://localhost:8051` no computador ou o endereço IP exibido no terminal pelo celular na mesma rede local.

## Estado Atual e Próximos Passos

- Aplicação funcional e estável para uso pessoal.
- Manter os arquivos estáticos na raiz para compatibilidade com execução direta e GitHub Pages.
