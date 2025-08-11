# Revisarei.com - Aplicações para Revisão de Textos e Correção de Redação ENEM

---

## Sobre o Projeto

Este repositório contém a implementação de um conjunto de páginas web para o site **Revisarei.com**, com foco em facilitar orçamentos de revisão de textos e atribuição de notas para redação do ENEM, seguindo boas práticas de desenvolvimento front-end, com código modular, limpo e fácil manutenção.

---

## Páginas Desenvolvidas

### 1. Página Principal - Orçamento de Revisão

- **Funcionalidade:**  
  Permite que o usuário selecione o tipo de texto (TCC, Redação ENEM, Dissertação, Tese, Outro), informe o preço por página, a quantidade de páginas, escolha se quer diagramação e informe o preço da diagramação.  
  O preço total é calculado automaticamente:  
  `(Preço por Página × Quantidade de Páginas) + Diagramação (se houver)`.

- **Componentes:**  
  - Select para tipo de texto, com opção para nome personalizado no caso de "Outro".  
  - Input para preço por página e quantidade de páginas.  
  - Checkbox para diagramação que habilita input para preço extra.  
  - Campo de resultado do preço total calculado dinamicamente.

---

### 2. Página "Meu Orçamento"

- **Funcionalidade:**  
  O usuário pode criar orçamentos personalizados, adicionando pacotes com nome, quantidade e preço.  
  A aplicação calcula o percentual de desconto baseado na comparação entre o preço unitário padrão e o preço do pacote.  
  É possível adicionar múltiplos pacotes dinamicamente.

- **Interface:**  
  - Select para escolher o tipo de texto já cadastrado.  
  - Campo para preço unitário daquele tipo.  
  - Botão "Adicionar Pacote" para incluir novos pacotes com campos: Nome, Quantidade (X), Preço (Y).  
  - Cálculo automático do desconto em porcentagem para cada pacote.  
  - Botão "Criar Pacote" que gera um texto editável com resumo do orçamento e pacotes adicionados.

---

### 3. Página "Correção de Redação do ENEM"

- **Funcionalidade:**  
  Facilita a atribuição das notas para as 5 competências da redação do ENEM.  
  Cada competência tem um select para escolher a nota (0, 40, 80, 120, 160, 200), iniciando em zero.  
  Um botão "Copiar" permite copiar todas as competências e notas atribuídas para a área de transferência.

- **Competências:**  
  1. Domínio da norma padrão  
  2. Compreensão da proposta e aplicação de conceitos  
  3. Interpretar argumentos em defesa de um ponto de vista  
  4. Conhecimento dos mecanismos linguísticos  
  5. Proposta de intervenção, respeitando os direitos humanos  

---

## Boas Práticas Adotadas

- **Single Responsibility Principle (SRP):** Cada função/módulo tem responsabilidade única e clara.  
- **Object Calisthenics:** Organização modular, código orientado a objetos ou modularização em JS para facilitar manutenção e escalabilidade.  
- **Sem lógica complexa nos componentes visuais:** A lógica está separada da UI, facilitando testes e manutenção.  
- **Mobile First e Responsividade:** Utilização de media queries para garantir boa experiência em dispositivos móveis e desktops.  
- **Estilo consistente:** A estética segue a identidade visual do Revisarei.com, incluindo header com título e footer.  
- **Modularidade e Estrutura Limpa:** Código organizado em arquivos separados (HTML, CSS, JS) com modularização para fácil expansão.

---

## Tecnologias Utilizadas

- HTML5 semântico  
- CSS3 com media queries (mobile-first)  
- JavaScript modular e organizado  
- Sem dependências externas (vanilla JS) para maior controle e leveza

---

## Como Executar

1. Clone o repositório:  
   ```bash
   git clone https://github.com/Leymarck/revisareiemjs.git


## Contato
Para dúvidas, sugestões ou suporte, entre em contato [Hudson Lopes](https://wa.me/5585981373759?text=Ol%C3%A1%2C%20tudo%20bem%3F%20Entrei%20em%20contato%20porque%20vi%20seu%20projeto%20no%20GitHub%3A%20https%3A%2F%2Fgithub.com%2FLeymarck%2Frevisareiemjs%20e%20achei%20muito%20interessante.%20Gostaria%20de%20conversar%20com%20voc%C3%AA%20sobre%20uma%20ideia%20de%20projeto%20que%20tenho%3A%20%5BDIGITE%20SUA%20IDEIA%20AQUI%5D%20Fico%20no%20aguardo%20para%20saber%20se%20podemos%20conversar%20melhor%20sobre%20isso.%20Grande%20abra%C3%A7o!)

