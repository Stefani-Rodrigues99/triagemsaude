# 🏥 SaúdeTriage - Aplicativo de Classificação de Sintomas Clínicos

## 📋 **VISÃO GERAL**

O **SaúdeTriage** é um aplicativo web desenvolvido para classificação de sintomas clínicos de forma digital e simplificada, auxiliando usuários na identificação do nível de gravidade do seu quadro clínico e direcionando-os às unidades de saúde adequadas em **Poços de Caldas - MG**.

### **🎯 Objetivo Principal**

Fornecer uma ferramenta intuitiva que permite aos usuários:

- Avaliar seus sintomas de forma rápida e segura
- Receber classificação baseada em critérios médicos
- Ser direcionado para a unidade de saúde apropriada (UBS, UPA ou Emergência)
- Localizar unidades de saúde próximas com integração de mapas

---

## 🚀 **FUNCIONALIDADES PRINCIPAIS**

### **1. Avaliação Inteligente de Sintomas**

- **Interface tipo chatbot** com perguntas individuais
- **30+ sintomas categorizados** em três níveis de gravidade
- **Análise de características específicas** (dor, sangramento, tipos, etc.)
- **Detecção automática de combinações perigosas** de sintomas

### **2. Sistema de Classificação Médica**

Baseado no documento clínico fornecido, classifica sintomas em:

#### 🟢 **Situações Leves (UBS)**

- Febre baixa (até 38°C)
- Dor de garganta leve, resfriado
- Dores de cabeça ocasionais
- Dor abdominal leve
- Dores musculares/articulares leves
- Reações alérgicas leves
- Acompanhamento de doenças crônicas

#### 🟡 **Situações Moderadas (UPA)**

- Febre alta persistente (>39°C)
- Crises de asma leves/moderadas
- Vômitos/diarreia persistentes
- Dor abdominal moderada/súbita
- Infecções de pele extensas
- Dores de cabeça intensas
- Pequenos acidentes/fraturas

#### 🔴 **Situações Graves (Emergência)**

- Dor no peito intensa
- Falta de ar intensa
- Sinais de AVC
- Traumas graves
- Convulsões
- Perda de consciência
- Sangramento intenso
- Reações alérgicas graves
- Emergências na gravidez

### **3. Análise de Combinações Perigosas**

O sistema detecta automaticamente combinações de sintomas que indicam maior gravidade:

- **Febre + Falta de ar** → Risco de pneumonia grave
- **Febre + Rigidez de nuca + Dor de cabeça** → Risco de meningite
- **Dor abdominal + Vômitos persistentes** → Risco de apendicite
- **Dor no peito + Falta de ar** → Risco de infarto
- **Dor de cabeça explosiva + Vômito** → Risco de hemorragia cerebral

### **4. Localização Inteligente**

- **Geolocalização automática** do usuário
- **Unidades de saúde reais** em Poços de Caldas - MG:
  - **4 UBS** (Unidades Básicas de Saúde)
  - **1 UPA** (Unidade de Pronto Atendimento 24h)
  - **2 Hospitais** de emergência
- **Cálculo de distância** e ordenação por proximidade
- **Integração com Google Maps** para direcionamento

### **5. Recursos Adicionais**

- **Histórico de avaliações** (armazenamento local)
- **Modo de emergência** com alertas visuais e sonoros
- **Acesso rápido ao SAMU 192**
- **Interface acessível** com navegação por teclado
- **Design responsivo** para dispositivos móveis

---

## 🛠️ **TECNOLOGIAS UTILIZADAS**

### **Frontend**

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Design responsivo com gradientes e animações
- **JavaScript (ES6+)**: Lógica de negócio e interatividade

### **APIs e Integrações**

- **Google Maps API**: Localização e direcionamento
- **Geolocation API**: Obtenção da localização do usuário
- **Local Storage**: Armazenamento do histórico

### **Design e UX**

- **Font Awesome**: Ícones médicos e de interface
- **CSS Grid/Flexbox**: Layout responsivo
- **Progressive Web App**: Otimizado para mobile

---

## 📱 **ESTRUTURA DA INTERFACE**

### **Tela Inicial**

- **Logo centralizado** com ícone de coração pulsante
- **Texto motivacional**: "Descubra em minutos para onde ir"
- **Tags visuais** das unidades (UBS, UPA, Emergência)
- **Botão de ação principal**: "Iniciar Autoavaliação"
- **Ações rápidas**: Como funciona, Histórico, SAMU 192

### **Fluxo de Avaliação**

- **Barra de progresso** visual
- **Perguntas individuais** com ícones ilustrativos
- **Botões de resposta** grandes e acessíveis
- **Navegação fluida** entre perguntas

### **Avaliação de Características**

- **Tela dedicada** para sintomas que necessitam detalhamento
- **Checkboxes interativos** para múltipla seleção
- **Categorização por gravidade** (leve, moderado, grave)

### **Tela de Resultados**

- **Cores temáticas** por nível de gravidade
- **Recomendação clara** da unidade apropriada
- **Lista de ações** a serem tomadas
- **Botões de ação**: Localizar unidade, Nova avaliação

### **Mapa e Localização**

- **Lista ordenada** por distância
- **Informações completas** (nome, endereço, telefone)
- **Integração direta** com Google Maps
- **Cálculo de distância** em tempo real

---

## 🏥 **UNIDADES DE SAÚDE CADASTRADAS**

### **UBS - Unidades Básicas de Saúde**

1. **UBS Centro** - Praça Senador Godoy, Centro
2. **UBS Vila Togni** - Rua Sergipe, Vila Togni
3. **UBS Jardim dos Estados** - Rua Mato Grosso, Jardim dos Estados
4. **UBS São José** - Rua João XXIII, São José

### **UPA - Unidade de Pronto Atendimento**

1. **UPA 24h Dr. Sérgio Braga** - Rua Padre Feijó, 675 - Centro

### **Emergências Hospitalares**

1. **Santa Casa de Poços de Caldas** - Rua Barão do Rio Branco, 369 - Centro
2. **Hospital das Clínicas Dr. Mário Monteiro** - Av. Coronel Virgílio Silva, 448

_Todas as unidades incluem endereço completo, telefone e coordenadas GPS para navegação._

---

## 🎨 **DESIGN E ACESSIBILIDADE**

### **Paleta de Cores**

- **Verde (#4CAF50)**: Sintomas leves (UBS)
- **Laranja (#FF9800)**: Sintomas moderados (UPA)
- **Vermelho (#F44336)**: Sintomas graves (Emergência)
- **Azul (#2196F3)**: Elementos de interface
- **Gradientes**: Fundo principal com tema médico

### **Tipografia**

- **Fonte**: Segoe UI (sistema)
- **Tamanhos responsivos** para diferentes dispositivos
- **Hierarquia clara** com títulos e subtítulos

### **Recursos de Acessibilidade**

- **Navegação por teclado** (Tab, Enter, ESC)
- **Alto contraste** para elementos importantes
- **Ícones descritivos** para cada categoria de sintoma
- **Textos alternativos** em elementos visuais
- **Suporte a leitores de tela**

### **Responsividade**

- **Mobile-first design**
- **Breakpoints otimizados** para tablets e desktop
- **Touch-friendly** com botões grandes
- **Layout adaptável** para diferentes orientações

---

## 🔧 **INSTALAÇÃO E USO**

### **Requisitos do Sistema**

- **Navegador moderno** (Chrome 70+, Firefox 65+, Safari 12+)
- **JavaScript habilitado**
- **Conexão com internet** (para mapas e geolocalização)
- **HTTPS** (requerido para geolocalização)

### **Instalação Local**

```bash
# 1. Clone ou baixe os arquivos
# 2. Estrutura de arquivos necessária:
/
├── index.html
├── styles.css
├── script.js
└── README.md

# 3. Configure a API do Google Maps
# Substitua "YOUR_API_KEY" no index.html pela sua chave da API

# 4. Abra em um servidor HTTP local ou hospedagem web
# (Não funciona diretamente com file:// devido às restrições de CORS)
```

### **Como Usar**

1. **Acesse o aplicativo** no navegador
2. **Clique em "Iniciar Autoavaliação"**
3. **Responda às perguntas** sobre seus sintomas
4. **Detalhe características** quando solicitado
5. **Receba a recomendação** de unidade adequada
6. **Localize a unidade** mais próxima
7. **Acesse o histórico** para consultas anteriores

---

## 🧠 **LÓGICA DE CLASSIFICAÇÃO**

### **Sistema de Pontuação**

- **Sintomas leves**: +10 pontos
- **Sintomas moderados**: +50 pontos
- **Sintomas graves**: +100 pontos
- **Características graves**: +75 pontos
- **Características moderadas**: +25 pontos
- **Combinações perigosas**: +200 pontos

### **Algoritmo de Decisão**

```javascript
// Pseudocódigo do algoritmo
function classificarRisco(sintomas, detalhes) {
  let pontuacao = 0;
  let nivel = "leve";

  // Analisar cada sintoma
  sintomas.forEach((sintoma) => {
    pontuacao += obterPontuacaoSintoma(sintoma);
  });

  // Analisar características específicas
  detalhes.forEach((detalhe) => {
    pontuacao += obterPontuacaoDetalhe(detalhe);
  });

  // Verificar combinações perigosas
  if (temCombinacoesPerigosas(sintomas)) {
    pontuacao += 200;
    nivel = "grave";
  }

  // Determinar nível final
  if (pontuacao >= 100) nivel = "grave";
  else if (pontuacao >= 50) nivel = "moderado";

  return nivel;
}
```

### **Validações de Segurança**

- **Qualquer sintoma grave** → Classificação automática como emergência
- **Combinações específicas** → Overrides para emergência
- **Múltiplos sintomas moderados** → Elevação para emergência
- **Características críticas** → Reclassificação imediata

---

## 📊 **MÉTRICAS E MONITORAMENTO**

### **Dados Coletados (Local)**

- **Histórico de avaliações** (últimas 10)
- **Sintomas mais selecionados**
- **Tempo médio de avaliação**
- **Localização aproximada** (apenas para cálculo de distâncias)

### **Privacidade**

- **Não há envio de dados** para servidores externos
- **Armazenamento local** apenas no dispositivo
- **Não há coleta de dados pessoais**
- **Anonimização** de informações de localização

---

## ⚠️ **AVISOS IMPORTANTES**

### **Limitações Médicas**

> ⚠️ **IMPORTANTE**: Este aplicativo é uma ferramenta de triagem inicial e **NÃO substitui consulta médica profissional**. Em caso de dúvida ou emergência, procure sempre atendimento médico presencial.

### **Situações de Emergência**

- **Sempre ligue 192** em situações de risco de vida
- **Não dependa exclusivamente** do aplicativo para decisões médicas
- **Procure ajuda imediata** se os sintomas piorarem

### **Responsabilidades**

- O aplicativo oferece **orientação inicial** baseada em protocolos médicos
- A **responsabilidade final** pela decisão de buscar atendimento é do usuário
- **Não há garantias** sobre precisão diagnóstica
- **Recomenda-se sempre** validação médica profissional

---

## 🔄 **PRÓXIMAS VERSÕES**

### **Funcionalidades Planejadas**

- [ ] **Integração com agenda médica** das unidades
- [ ] **Chatbot com IA** para perguntas mais naturais
- [ ] **Notificações push** para acompanhamento
- [ ] **Modo offline** com dados cached
- [ ] **Integração com SUS** para informações de fila
- [ ] **Suporte a outros idiomas**
- [ ] **Versão mobile nativa** (PWA)

### **Melhorias Técnicas**

- [ ] **Cache de mapas** para uso offline
- [ ] **Compressão de imagens** para melhor performance
- [ ] **Lazy loading** de recursos
- [ ] **Service Worker** para PWA completo
- [ ] **Testes automatizados** (Jest/Cypress)

---

## 📞 **CONTATOS E SUPORTE**

### **Telefones de Emergência**

- **SAMU**: 192
- **Bombeiros**: 193
- **Polícia**: 190

### **Unidades de Saúde - Poços de Caldas**

- **UPA 24h Dr. Sérgio Braga**: (35) 3697-1900
- **Santa Casa**: (35) 3697-3000
- **Hospital das Clínicas**: (35) 3697-4000

### **Desenvolvimento**

- **Versão**: 1.0.0
- **Última atualização**: Setembro 2024
- **Compatibilidade**: Navegadores modernos
- **Licença**: Uso educacional e de pesquisa

---

## 📚 **REFERÊNCIAS TÉCNICAS**

### **Documentação Base**

- Baseado no documento: "📊 Classificação de sintomas clínicos mais frequentes"
- **Protocolos médicos** de triagem hospitalar
- **Diretrizes do Ministério da Saúde** brasileiro
- **Boas práticas** de UX/UI para aplicações médicas

### **APIs e Bibliotecas**

- [Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript)
- [Font Awesome Icons](https://fontawesome.com/)
- [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)
- [Local Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

---

## ✨ **CONCLUSÃO**

O **SaúdeTriage** representa uma solução moderna e acessível para triagem inicial de sintomas clínicos, combinando tecnologia web avançada com protocolos médicos estabelecidos.

**Características destacadas**:

- ✅ **Interface intuitiva** adequada para todas as idades
- ✅ **Classificação médica confiável** baseada em protocolos
- ✅ **Localização precisa** de unidades de saúde
- ✅ **Recursos de emergência** integrados
- ✅ **Design responsivo** para todos os dispositivos
- ✅ **Privacidade garantida** com armazenamento local

Esta ferramenta visa contribuir para um **sistema de saúde mais eficiente**, direcionando usuários para o nível de atendimento adequado e reduzindo sobrecarga nas unidades de emergência.

---

_Desenvolvido com ❤️ para melhorar o acesso à saúde em Poços de Caldas - MG_
