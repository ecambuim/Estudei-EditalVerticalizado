# 📖 Estudei – Edital Verticalizado

Aplicação web *single-file* (HTML, CSS e JavaScript puro) desenvolvida para organizar e acompanhar os estudos do concurso de **Fiscal de Tributos da Prefeitura de São Miguel do Araguaia-GO** (banca Verbena UFG). 

Funciona 100% no navegador, sem necessidade de servidor ou instalação, salvando todo o progresso automaticamente no `localStorage`.

---

## ✨ Funcionalidades

- **⏱️ Cronômetro de Estudos**
  - Inicie, pause, retome e pare sessões de estudo em tempo real.
  - Registre disciplina, tópico, tipo de estudo (*Teoria, Questões, Simulado, Lei Seca, Jurisprudência ou Discursiva*), acertos, erros e observações.
  - Soma automática das horas registradas no dia.

- **✏️ Inserção Manual & Edição**
  - Adicione sessões passadas manualmente informando data, duração (horas, minutos e segundos), disciplina, assunto, tipo, questões, acertos, erros e observações.
  - Edite ou remova qualquer registro diretamente pelo histórico.

- **📅 Calendário Interativo**
  - Visualização mensal com destaque para o dia atual e dias com registros de estudo.
  - Exibe o total de horas estudadas por dia e permite clicar em qualquer data para editar rapidamente os dados.

- **📊 Análise de Desempenho & Progresso**
  - Painel geral com percentual de conclusão do edital, acertos, erros, total de questões e aproveitamento.
  - Filtros por disciplina e período (7, 14, 30 dias ou todo o período).
  - Barras de progresso individuais por disciplina.

- **🎯 Metas de Estudo**
  - Acompanhamento de metas semanais de **horas** e **questões** (preenchimento automático com base no histórico da semana atual).
  - Metas de **conclusão do edital (%)** e **aproveitamento (%)**.

- **📋 Edital Verticalizado**
  - Conteúdo programático completo dividido em 4 disciplinas:
    1. Conhecimentos Específicos
    2. Língua Portuguesa
    3. Raciocínio Lógico-Matemático
    4. Realidade Étnica, Social, Histórica, Geográfica, Cultural, Política e Econômica de Goiás e São Miguel do Araguaia-GO
  - Checkbox para marcar tópicos como concluídos (com registro automático de data e hora), lançamento de acertos/erros por tópico e filtros (*Todos, Pendentes, Concluídos, Com Questões*).

- **🔁 Cronograma de Revisões**
  - Agendamento automático ao finalizar o cronômetro com intervalos pré-definidos (7, 15, 21, 30 dias) ou personalizados.
  - Agrupamento por status: *Atrasadas, Revisar Hoje, Esta Semana, Próximas* e *Concluídas*.

- **📅 Histórico Completo**
  - Tabela com todos os registros, filtros por disciplina e período, e resumo com dias estudados, total de horas, questões e média diária.

- **💾 Persistência e Backup**
  - Salvamento automático e manual no `localStorage` do navegador.
  - Exportação e restauração de backup em arquivo `.json` para evitar perda de dados ao limpar o cache ou trocar de dispositivo.

- **⏳ Contagem Regressiva**
  - Exibição na barra lateral das informações do concurso e contagem regressiva para a data da prova (`18/10/2026`).

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**
- **CSS3** (layout responsivo com Flexbox/Grid, variáveis CSS e fontes *Nunito* e *Inter* via Google Fonts)
- **JavaScript (Vanilla)**
- **Web Storage API (`localStorage`)**

---

## 🚀 Como Usar

1. Baixe ou clone este repositório.
2. Abra o arquivo `EstudeiAPP.html` em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).
3. Pronto! Comece a usar o cronômetro, marcar seus tópicos concluídos e acompanhar seu desempenho.

> **Dica:** Como os dados ficam salvos localmente no navegador, utilize o botão **Exportar backup** na barra lateral periodicamente para guardar uma cópia de segurança em `.json`.

---

## 🔧 Como Adaptar para Outro Concurso

Todo o conteúdo é facilmente configurável dentro da tag `<script>` no arquivo `EstudeiAPP.html`:

- Altere o objeto `CONCURSO_INFO` com os dados do seu concurso, cargo, banca e data da prova.
- Edite o array `EDITAL` com as disciplinas, grupos e tópicos desejados.
- Atualize a constante `KEY` para um identificador único (evitando conflito com outros editais salvos no mesmo navegador).

---

## 📱 Responsividade

A interface se adapta automaticamente a diferentes tamanhos de tela, reorganizando o cronômetro, calendário, filtros e cartões de metas para uso em desktops, tablets e celulares.
```[cite: 1]
