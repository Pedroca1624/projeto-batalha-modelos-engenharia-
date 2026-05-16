# ⚔️ SM3 - Batalha de Modelos & Engenharia de Prompt (XML)

## 📝 Descrição do Projeto
Este laboratório consistiu no desenvolvimento de um **Prompt Estruturado em XML** para a geração de uma interface *Single Page* (HTML5/CSS3). O objetivo central foi realizar um benchmarking entre 7 modelos de linguagem para avaliar a precisão técnica e a aderência a instruções complexas.

Desenvolvido como parte da disciplina de **Engenharia de Prompt e Aplicações em IA (2026.1)** na UNICID.


## 🧪 Estrutura do Prompt XML
Utilizamos tags customizadas para segmentar as diretrizes de design das obrigatoriedades técnicas, garantindo menor ambiguidade:

```xml
<tarefa>
  <objetivo>Criar uma página HTML5 única com CSS3 interno.</objetivo>
  <tema>Receita de bolos</tema>
  <diretrizes_design>
    <layout>Responsivo e minimalista.</layout>
    <paleta_cores>Marrom e Bege</paleta_cores>
    <tipografia>Sans-serif para títulos, Serif para corpo.</tipografia>
  </diretrizes_design>
  <obrigatoriedades_tecnicas>
    <item>Menu de navegação funcional (âncoras).</item>
    <item>Seção de galeria e rodapé funcional.</item>
    <item>Conteúdo específico: Bolo de chocolate.</item>
  </obrigatoriedades_tecnicas>
  <metrica_obrigatoria>Estimativa de tokens gerados.</metrica_obrigatoria>
</tarefa>
```
### 📊 Resultados Comparativos

| Critério | ChatGPT | Gemini | DeepSeek | Qwen | Grok | Maritaca | Claude |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Precisão do Prompt | 7/10 | 9/10 | 7/10 | 7/10 | 8,5/10 | 7/10 | **10/10** |
| Precisão do HTML | 6,5/10 | 9/10 | 7/10 | 4/10 | 8/10 | Ok | **10/10** |
| Criatividade | 3/10 | 9/10 | 7/10 | 3/10 | 8/10 | Nenhuma | **10/10** |
| Bugs | 1 erro | 1 erro | 2 erros | 0 erros | 1 erro | 1 erro | **Nenhum** |
| Tokens Gastos | ~1000 | ~1450 | ~3000 | ~1450 | ~4820 | ~1300 | **~10500** |

### 🏆 Conclusões
* **Liderança Técnica:** O Claude demonstrou a melhor performance global, executando animações e estruturas de design avançadas com 100% de aproveitamento do prompt.
* **Consumo de Tokens:** Identificamos que a qualidade estética está diretamente ligada à verbosidade do modelo; o Claude utilizou o dobro de tokens da média para garantir o refinamento visual.
* **Veredito:** Para prototipagem de front-end complexo via IA, a estruturação em XML provou ser a técnica mais eficiente para controle de output.

### 🚀 Tecnologias Utilizadas
* **Prompting:** XML estruturado.
* **Front-end:** HTML5 e CSS3.
* **Modelos:** Claude 3.5, GPT-4o, Gemini Pro, DeepSeek, Qwen, Grok e Sabiá (Maritaca).
