   <!-- Configuração e importação do MathJax para renderizar LaTeX -->
<script>
  MathJax = {
    tex: {
      inlineMath: [['\\(', '\\)']],
      displayMath: [['$$', '$$']]
    },
    svg: {
      fontCache: 'global'
    }
  };
</script>
<script type="text/javascript" id="MathJax-script" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js">
</script>

<!-- Fim da configuração.-->
<style>
  .site-footer { display: none; }

  .page-header .btn { display: none; }
  
  .page-header {
      background-image: url("gradiente descendente.png");
      background-size: cover;
      background-position: center;
      box-shadow: inset 0 0 0 2000px rgba(0, 0, 0, 0.5); 
  }

   h3 {
      color: #005A9C !important; 
  }

   <style>
  .site-footer { display: none; }

  .page-header .btn { display: none; }
  
  .page-header {
      background-image: url("gradiente descendente.png");
      background-size: cover;
      background-position: center;
      box-shadow: inset 0 0 0 2000px rgba(0, 0, 0, 0.5); 
  }

   h3 {
      color: #005A9C !important; 
  }

  .main-content a.meeting-link {
      display: inline-block;
      padding: 10px 22px;
      margin: 10px 0 25px 0;
      background-color: #005A9C;
      color: #ffffff;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
      transition: background-color 0.2s ease;
  }

  .main-content a.meeting-link:hover {
      background-color: #003f6e;
      color: #ffffff;
      text-decoration: none;
  }
  .main-content a.slides-link {
      display: inline-block;
      padding: 10px 22px;
      margin: 10px 0 25px 8px;
      background-color: #ffffff;
      color: #005A9C;
      border: 2px solid #005A9C;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
      transition: background-color 0.2s ease, color 0.2s ease;
  }

  .main-content a.slides-link:hover {
      background-color: #005A9C;
      color: #ffffff;
      text-decoration: none;
  }
</style>

Acompanhe nossa agenda de apresentações e discussões, da mais recente a mais antiga.

---

### Métodos geodésicos para otimização com preservação de restrições via geometria induzida por parametrização

**Palestrante:** Prof. Dr. Heudson Mirandola

**Data:** 07 de dezembro de 2026 às 17:00  

**Resumo:**  
Em otimização convexa com restrições, propomos uma alternativa aos métodos projetados: induzir uma geometria riemanniana diretamente sobre o conjunto viável a partir de uma parametrização suave. Retas euclidianas em coordenadas de carta tornam-se geodésicas explícitas de Levi-Civita, produzindo métodos de primeira ordem livres de projeção que preservam a viabilidade por construção — o Geodesic Gradient Descent (GGD) e sua variante acelerada. O fluxo de gradiente natural admite taxa O(1/t) sob convexidade geodésica, e as taxas euclidianas clássicas transferem-se para regiões de carta sob hipóteses intrínsecas. No ortante positivo, provamos que o levantamento quadrático é global, eliminando a restrição de tempo de saída e cobrindo minimizadores na fronteira. Experimentos no ortante, no simplex e no cone SPD comparam o método com gradiente projetado e mirror descent.

Trabalho em colaboração com Amit Bhaya (Coppe/UFRJ) e Claudio Mayrink Verdun (MIT e Havard). 

<a href="https://meet.google.com/dyn-mmvy-zac" class="meeting-link" target="_blank">Acessar Videochamada</a>

---


### Otimização em Variedades Riemannianas - part.3

**Palestrante:** Prof. Dr. Marcos Alexandrino

**Data:** 30 de novembro de 2026 às 17:00  

**Resumo:**  
Nesta palestra iremos finalizar o tópico com garantias de convergência de vetores "tipo gradiente" e abordar técnicas recentes de Otimização. Motivados pelo algoritmo do gradiente descendente, vamos propor pequenas alterações que flexibilizam o algoritmo e ainda sim permitirão garantir convergência do algoritmo em condições naturais (tanto para Machine Learning quanto para análise).


---


### Otimização em Variedades Riemannianas - part.2

**Palestrante:** Prof. Dr. Marcos Alexandrino

**Data:** 09 de novembro de 2026 às 17:00  

**Resumo:**  
Nesta palestra iremos abordar técnicas recentes de Otimização  Geometria Riemanniana para procurar candidatos a mínimos locais de uma função em uma variedade Riemanniana (ou mais geralmente uma variedade de Hilbert fortemente Riemanniana). Motivados pelo algoritmo do gradiente descendente, vamos propor pequenas alterações que flexibilizam o algoritmo e ainda sim permitirão garantir convergência do algoritmo em condições naturais (tanto para Machine Learning quanto para análise).

<i>Os links dos seminários são postados próximo a data.</i> 


---


### Otimização em Variedades Riemannianas

**Palestrante:** Prof. Dr. Marcos Alexandrino

**Data:** 05 de outubro de 2026 às 17:00  

**Resumo:**  
Motivados por um problema de Aprendizado de Máquina, introduziremos o algoritmo do gradiente descendente Riemanniano. Exploraremos diversas questões acerca da convergência da sequência gerada por este algoritmo, incluindo a convergência fraca, a convergência forte e a convergência para um mínimo local. 

<i>Os links dos seminários são postados próximo a data.</i> 



---

### Teorema da Aproximação Universal e Otimização Riemanniana 
**Palestrante:** MsC. Monica M. F. Drechsler  
**Data:** 21 de setembro de 2026 às 17:00  
**Resumo:**  
Nesta palestra daremos continuidade a discussão inicial do que é aprendizado de máquina chegando a pergunta: por que redes neurais são eficientes? Além disso, uma breve discussão com resultados obtidos ao utilizar otimização Riemanniana em um problema de aprendizado supervisionado. 

<i>Os links dos seminários são postados próximo a data.</i> 

<a href="{{ site.baseurl }}/slides/Presentation-Seminars-Geometry-and-ML.html" class="slides-link" target="_blank">Ver Slides</a>

---

### Boas vindas e introdução ao aprendizado de máquina
**Palestrante:** MsC. Monica M. F. Drechsler  
**Data:** 14 de setembro de 2026 às 17:00  
**Resumo:**  
Neste seminário, damos início as palestras do seminário falando sobre o que é aprendizado de máquina do ponto de vista matemático, detalhando caminhos que podem ser seguidos.

<i>Os links dos seminários são postados próximo a data.</i> 

<a href="{{ site.baseurl }}/slides/Apresentacao-Seminarios-Geometria-e-ML.html" class="slides-link" target="_blank">Ver Slides</a>










