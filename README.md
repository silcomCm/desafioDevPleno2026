# 🏭 Desafio Técnico: Sistema MRP Avançado
**Planejamento de Necessidades de Materiais para Fábrica de Bicicletas e Computadores - Nível Pleno**

---

## 📋 **Visão Geral do Projeto**

Você é responsável por desenvolver um sistema web de **MRP (Material Requirements Planning)** para uma empresa que fabrica dois produtos: **bicicletas** e **computadores**. O sistema deve calcular automaticamente as necessidades de compra de componentes considerando estruturas complexas de materiais (BOM multinível), lead times de fornecedores, lotes mínimos de compra e múltiplas opções de fornecimento.

### **Problema a Resolver**
A empresa precisa de um sistema robusto que não apenas calcule o que comprar, mas também **quando comprar**, **de quem comprar** e **quanto comprar** considerando restrições reais de fornecimento e estruturas complexas de componentes.

---

## 🔧 **Especificação dos Produtos (BOM Multinível)**

### **Bicicleta** (1 unidade requer):
- **2** rodas completas
  - Cada roda completa requer:
    - **1** aro de alumínio
    - **1** pneu
    - **6** raios
- **1** quadro montado
  - Cada quadro montado requer:
    - **1** tubo principal
    - **2** tubos laterais
    - **8** parafusos M6
- **1** guidão

### **Computador** (1 unidade requer):
- **1** gabinete
- **1** placa-mãe montada
  - Cada placa-mãe montada requer:
    - **1** placa-mãe base
    - **1** chipset
    - **4** capacitores
- **2** pentes de memória RAM

---

## 🎯 **Funcionalidades Obrigatórias**

### **1. Módulo de Gerenciamento de Componentes**
**Endpoints:** `/api/componentes`

**Funcionalidades:**
- CRUD completo de componentes (incluindo componentes compostos e matérias-primas)
- Definir estrutura BOM (Bill of Materials) multinível
- Cadastrar componentes como "composto" ou "matéria-prima"
- Visualizar hierarquia completa de componentes

**Componentes do Sistema:**

**Matérias-Primas (não possuem subcomponentes):**
- Aro de alumínio
- Pneu
- Raios
- Tubo principal
- Tubos laterais
- Parafusos M6
- Guidão
- Gabinete
- Placa-mãe base
- Chipset
- Capacitores
- Memória RAM

**Componentes Compostos:**
- Roda completa
- Quadro montado
- Placa-mãe montada

**Produtos Finais:**
- Bicicleta
- Computador

### **2. Módulo de Gerenciamento de Fornecedores**
**Endpoints:** `/api/fornecedores`

**Funcionalidades:**
- CRUD de fornecedores
- Associar componentes a múltiplos fornecedores
- Configurar para cada relação fornecedor-componente:
  - **Preço unitário**
  - **Lead time** (prazo de entrega em dias)
  - **Lote mínimo de compra**
  - **Disponibilidade** (ativo/inativo)

**Exemplo de Cadastro:**

| Componente | Fornecedor | Preço | Lead Time | Lote Mínimo |
|------------|------------|-------|-----------|-------------|
| Parafusos M6 | Parafusos Brasil | R$ 0,10 | 5 dias | 100 unidades |
| Parafusos M6 | FastParts | R$ 0,12 | 2 dias | 50 unidades |
| Chipset | Tech Components | R$ 45,00 | 15 dias | 1 unidade |
| Aro de alumínio | Metal Pro | R$ 35,00 | 7 dias | 10 unidades |

### **3. Módulo de Gerenciamento de Estoque**
**Endpoints:** `/api/estoque`

**Funcionalidades:**
- Visualizar estoque atual de todos os componentes (apenas matérias-primas)
- Atualizar quantidade em estoque
- Definir estoque mínimo de segurança por componente
- Alertas visuais quando estoque abaixo do mínimo
- Histórico de movimentações de estoque

### **4. Módulo de Planejamento MRP Avançado**
**Endpoints:** `/api/mrp`

**Funcionalidades:**

**Entrada:**
- Formulário para inserir:
  - Quantidade de bicicletas a produzir
  - Quantidade de computadores a produzir
  - Data desejada de conclusão da produção

**Processamento:**
- Calcular necessidades brutas expandindo todo o BOM multinível
- Calcular necessidades líquidas considerando estoque atual
- Aplicar regras de lote mínimo de compra
- Considerar lead time dos fornecedores
- Sugerir melhor fornecedor baseado em critérios configuráveis:
  - Menor preço
  - Menor lead time
  - Melhor custo-benefício (preço × lead time)

**Saída:**
- Tabela detalhada com plano de compras contendo:
  - Componente necessário
  - Quantidade necessária (bruta)
  - Quantidade em estoque
  - Quantidade a comprar (líquida, ajustada por lote mínimo)
  - Fornecedor sugerido
  - Preço unitário
  - Custo total
  - Lead time
  - Data recomendada de pedido (data conclusão - lead time)
- **Exportação em CSV/Excel** do plano de compras
- Valor total estimado da compra
- Cronograma de pedidos

### **5. Módulo de Relatórios**
**Endpoints:** `/api/relatorios`

**Funcionalidades:**
- Exportar plano de compras em formato CSV
- Exportar plano de compras em formato Excel (XLSX)
- Incluir resumo executivo com:
  - Custo total estimado
  - Quantidade de fornecedores envolvidos
  - Lead time crítico (maior prazo)
  - Alertas de componentes com estoque crítico

---

## 💡 **Exemplo Prático Completo**

### **Cenário Inicial - Estoque Cadastrado (apenas matérias-primas):**
```
Aros de alumínio: 15 unidades
Pneus: 20 unidades
Raios: 100 unidades
Tubos principais: 8 unidades
Tubos laterais: 10 unidades
Parafusos M6: 150 unidades
Guidões: 12 unidades
Gabinetes: 5 unidades
Placas-mãe base: 8 unidades
Chipsets: 6 unidades
Capacitores: 40 unidades
Memórias RAM: 15 unidades
```

### **Fornecedores Cadastrados:**
```
Parafusos M6:
  - Parafusos Brasil: R$ 0,10 | 5 dias | Lote: 100 un
  - FastParts: R$ 0,12 | 2 dias | Lote: 50 un

Chipset:
  - Tech Components: R$ 45,00 | 15 dias | Lote: 1 un
  - Import Tech: R$ 42,00 | 20 dias | Lote: 5 un

Aro de alumínio:
  - Metal Pro: R$ 35,00 | 7 dias | Lote: 10 un
  - AlumCorp: R$ 38,00 | 3 dias | Lote: 5 un
```

### **Solicitação de Produção:**
- **10 bicicletas**
- **5 computadores**
- **Data de conclusão:** 30 dias a partir de hoje

### **Cálculos Automáticos do Sistema:**

#### **Passo 1: Explosão do BOM (Necessidades Brutas)**

**Para 10 Bicicletas:**
- 10 bicicletas × 2 rodas = 20 rodas completas
  - 20 rodas × 1 aro = **20 aros de alumínio**
  - 20 rodas × 1 pneu = **20 pneus**
  - 20 rodas × 6 raios = **120 raios**
- 10 bicicletas × 1 quadro = 10 quadros montados
  - 10 quadros × 1 tubo principal = **10 tubos principais**
  - 10 quadros × 2 tubos laterais = **20 tubos laterais**
  - 10 quadros × 8 parafusos = **80 parafusos M6**
- 10 bicicletas × 1 guidão = **10 guidões**

**Para 5 Computadores:**
- 5 computadores × 1 gabinete = **5 gabinetes**
- 5 computadores × 1 placa-mãe montada = 5 placas montadas
  - 5 placas × 1 placa base = **5 placas-mãe base**
  - 5 placas × 1 chipset = **5 chipsets**
  - 5 placas × 4 capacitores = **20 capacitores**
- 5 computadores × 2 memórias = **10 memórias RAM**

#### **Passo 2: Cálculo de Necessidades Líquidas**

| Componente | Necessário | Em Estoque | Necessidade Líquida |
|------------|------------|------------|---------------------|
| Aros de alumínio | 20 | 15 | 5 |
| Pneus | 20 | 20 | 0 |
| Raios | 120 | 100 | 20 |
| Tubos principais | 10 | 8 | 2 |
| Tubos laterais | 20 | 10 | 10 |
| Parafusos M6 | 80 | 150 | 0 |
| Guidões | 10 | 12 | 0 |
| Gabinetes | 5 | 5 | 0 |
| Placas-mãe base | 5 | 8 | 0 |
| Chipsets | 5 | 6 | 0 |
| Capacitores | 20 | 40 | 0 |
| Memórias RAM | 10 | 15 | 0 |

#### **Passo 3: Ajuste por Lote Mínimo e Seleção de Fornecedor**

**Exemplo - Aros de Alumínio:**
- Necessidade líquida: 5 unidades
- Fornecedores disponíveis:
  - Metal Pro: R$ 35,00 | 7 dias | Lote: 10 un → Custo: R$ 350,00 | Entrega: dia -7
  - AlumCorp: R$ 38,00 | 3 dias | Lote: 5 un → Custo: R$ 190,00 | Entrega: dia -3
- **Sistema sugere:** AlumCorp (menor custo total mesmo com preço unitário maior)

### **Tela do MRP Esperada:**

| Componente | Necessário | Estoque | Líquido | Lote Mín | A Comprar | Fornecedor | Preço Unit | Total | Lead Time | Pedir em |
|------------|------------|---------|---------|----------|-----------|------------|------------|-------|-----------|----------|
| Aros | 20 | 15 | 5 | 5 | **5** | AlumCorp | R$ 38,00 | R$ 190,00 | 3 dias | Dia -3 |
| Raios | 120 | 100 | 20 | 50 | **50** | Raios Tech | R$ 0,50 | R$ 25,00 | 10 dias | Dia -10 |
| Tubos principais | 10 | 8 | 2 | 1 | **2** | Metal Pro | R$ 25,00 | R$ 50,00 | 7 dias | Dia -7 |
| Tubos laterais | 20 | 10 | 10 | 5 | **10** | Metal Pro | R$ 15,00 | R$ 150,00 | 7 dias | Dia -7 |

**Resumo:**
- **Custo Total Estimado:** R$ 415,00
- **Lead Time Crítico:** 10 dias (Raios)
- **Data Recomendada Primeiro Pedido:** 20 dias antes da conclusão
- **Fornecedores Envolvidos:** 3

---

## 🛠️ **Requisitos Técnicos**

### **Tecnologias Obrigatórias**
- **Backend:** PHP puro (sem frameworks) - versão 8.0 ou superior
- **Arquitetura:** API RESTful separada do frontend
- **Frontend:** HTML, CSS, JavaScript (pode usar bibliotecas como Bootstrap/Tailwind para estilo)
- **Banco de Dados:** MySQL, PostgreSQL ou SQLite com **SQL puro** (sem ORMs)

### **Arquitetura Obrigatória**

**Separação de Camadas:**
```
├── api/                    # Backend - API REST
│   ├── controllers/       # Controladores das rotas
│   ├── models/            # Lógica de negócio e acesso a dados
│   ├── services/          # Serviços (cálculos MRP, explosão BOM)
│   ├── database/          # Conexão e queries
│   └── index.php          # Router principal
│
├── frontend/              # Frontend - Interface web
│   ├── pages/            # Páginas HTML
│   ├── js/               # JavaScript (chamadas à API)
│   ├── css/              # Estilos
│   └── index.html        # Página principal
│
└── database/
    ├── schema.sql        # Estrutura do banco
    └── seeds.sql         # Dados iniciais para teste
```

### **Funcionalidades Técnicas Obrigatórias**

**API REST:**
- ✅ Endpoints RESTful seguindo convenções (GET, POST, PUT, DELETE)
- ✅ Respostas em JSON padronizadas
- ✅ Códigos HTTP apropriados (200, 201, 400, 404, 500)
- ✅ Validação de dados de entrada
- ✅ Tratamento de erros com mensagens claras

**Banco de Dados:**
- ✅ Modelagem normalizada (mínimo 3FN)
- ✅ Uso adequado de chaves primárias e estrangeiras
- ✅ Índices em campos de busca frequente
- ✅ Queries SQL otimizadas
- ✅ Consultas recursivas ou estratégia adequada para BOM multinível

**Cálculos MRP:**
- ✅ Algoritmo de explosão de BOM recursivo ou iterativo
- ✅ Cálculo correto de necessidades líquidas
- ✅ Aplicação de regras de lote mínimo
- ✅ Seleção inteligente de fornecedores
- ✅ Cálculo de datas considerando lead time

**Exportação:**
- ✅ Geração de CSV com plano de compras completo
- ✅ Geração de Excel (XLSX) com formatação básica
- ✅ Incluir todos os dados relevantes (componente, quantidade, fornecedor, valores, datas)

**Frontend:**
- ✅ Interface responsiva e intuitiva
- ✅ Formulários com validação client-side
- ✅ Feedback visual de operações (loading, sucesso, erro)
- ✅ Comunicação assíncrona com a API (AJAX/Fetch)

---

## 📁 **Estrutura de Entrega Obrigatória**
```
desafio-dev-pleno-2025-[seu-nome]/
├── README.md                          # Documentação principal
├── ARCHITECTURE.md                    # Decisões arquiteturais
├── database/
│   ├── schema.sql                     # Script de criação do banco
│   └── seeds.sql                      # Dados de exemplo
├── api/                               # Backend
│   ├── index.php                      # Entry point da API
│   ├── config/
│   │   └── database.php              # Configurações
│   ├── controllers/
│   ├── models/
│   ├── services/
│   └── utils/
├── frontend/                          # Frontend
│   ├── index.html
│   ├── pages/
│   ├── js/
│   └── css/
└── docs/
    ├── api-documentation.md           # Documentação dos endpoints
    └── database-model.md              # Modelo de dados
```

### **Conteúdo Obrigatório do README.md**

1. **Visão Geral do Projeto**
   - Descrição breve
   - Principais funcionalidades implementadas

2. **Pré-requisitos**
   - Versões exatas de software necessárias
   - Extensões PHP requeridas

3. **Instalação e Configuração**
   - Passo a passo detalhado
   - Configuração do banco de dados
   - Configuração de variáveis de ambiente

4. **Como Executar**
   - Comandos para iniciar o projeto
   - URLs de acesso

5. **Como Usar o Sistema**
   - Fluxo básico de uso
   - Exemplos práticos

6. **Estrutura do Projeto**
   - Explicação da organização de pastas
   - Responsabilidade de cada camada

7. **Testes Manuais**
   - Cenários de teste sugeridos
   - Dados de exemplo incluídos

### **Conteúdo Obrigatório do ARCHITECTURE.md**

Este documento é **crucial** para avaliar seu nível pleno. Deve conter:

1. **Decisões Arquiteturais**
   - Por que escolheu essa estrutura de pastas?
   - Como organizou a separação de responsabilidades?
   - Por que optou por determinado padrão de design?

2. **Modelagem do Banco de Dados**
   - Diagrama ER ou descrição textual das tabelas
   - Justificativa das relações
   - Por que escolheu determinados tipos de dados?
   - Estratégia de índices

3. **Algoritmo de Explosão de BOM**
   - Como resolveu o problema de BOM multinível?
   - Recursivo ou iterativo? Por quê?
   - Complexidade algorítmica (Big O)
   - Trade-offs da solução escolhida

4. **Estratégia de Seleção de Fornecedores**
   - Qual critério usou (preço, lead time, custo-benefício)?
   - Como tratou empates?
   - Essa escolha é configurável?

5. **Trade-offs e Limitações**
   - O que você sacrificou em nome de simplicidade/prazo?
   - Quais melhorias faria com mais tempo?
   - Quais cenários extremos seu sistema não trata bem?

6. **Escalabilidade**
   - Seu sistema suporta quantos produtos/componentes?
   - Onde estão os gargalos de performance?
   - Como melhoraria para produção?

### **Documentação de API (api-documentation.md)**

Documentar todos os endpoints:

**Exemplo:**
```
### GET /api/componentes

**Descrição:** Lista todos os componentes cadastrados

**Query Parameters:**
- tipo (opcional): "materia-prima" | "composto" | "produto"

**Resposta de Sucesso (200):**
{
  "success": true,
  "data": [
    {
      "id": 1,
      "nome": "Parafusos M6",
      "tipo": "materia-prima",
      "unidade_medida": "unidade"
    }
  ]
}

**Resposta de Erro (500):**
{
  "success": false,
  "error": "Mensagem de erro"
}
```

---

## 🎯 **Critérios de Avaliação**

### **1. Funcionalidade (25%)**
- ✅ Todas as funcionalidades obrigatórias implementadas
- ✅ Cálculos de MRP corretos (BOM multinível, lote mínimo, lead time)
- ✅ Sistema funciona end-to-end sem erros
- ✅ Exportação CSV/Excel funcional

### **2. Arquitetura e Código (30%)**
- ✅ Separação clara de camadas (API/Frontend)
- ✅ Código bem estruturado e organizado
- ✅ Princípios SOLID aplicados adequadamente
- ✅ Reutilização de código
- ✅ Tratamento adequado de erros
- ✅ Validações em múltiplas camadas
- ✅ Código legível com nomenclatura clara

### **3. Banco de Dados (15%)**
- ✅ Modelagem normalizada e eficiente
- ✅ Uso correto de relacionamentos
- ✅ Índices adequados
- ✅ Queries otimizadas
- ✅ Estratégia eficiente para BOM multinível

### **4. Justificativas e Trade-offs (20%)**
- ✅ **ARCHITECTURE.md** completo e bem fundamentado
- ✅ Explicação clara de decisões técnicas
- ✅ Consciência de limitações e melhorias possíveis
- ✅ Demonstração de pensamento crítico
- ✅ Análise de complexidade e performance

### **5. Documentação (10%)**
- ✅ README claro e completo
- ✅ Instruções de instalação funcionais
- ✅ Documentação de API clara
- ✅ Comentários em código quando necessário
- ✅ Dados de exemplo para teste

---

## 🎤 **Apresentação Técnica (30 minutos)**

Após a entrega do código, você fará uma apresentação técnica cobrindo:

### **Parte 1: Demonstração (10 minutos)**
- Demonstração ao vivo do sistema funcionando
- Executar um cenário completo de MRP
- Mostrar exportação CSV/Excel

### **Parte 2: Explicação Arquitetural (15 minutos)**
Prepare slides ou diagrama para explicar:
- Arquitetura geral do sistema
- Modelagem do banco de dados
- Algoritmo de explosão de BOM
- Lógica de seleção de fornecedores
- Principais desafios encontrados e como resolveu

### **Parte 3: Perguntas Técnicas (5 minutos)**
Esteja preparado para responder:
- Por que tomou determinadas decisões?
- Como trataria cenário X ou Y?
- O que mudaria se tivesse mais tempo?
- Como escalaria o sistema para produção?

**Dicas para a Apresentação:**
- Seja objetivo e técnico
- Use diagramas visuais quando possível
- Demonstre domínio sobre o código que escreveu
- Seja honesto sobre limitações e melhorias

---

## ⏰ **Informações de Prazo**

**Tempo:** 5 dias úteis

**Entrega:**
1. **Código fonte:** Repositório Git com todo o código
2. **Documentação:** README.md, ARCHITECTURE.md e api-documentation.md
3. **Apresentação:** Preparar material (slides/diagramas) para apresentação técnica

### 📝 **Instruções de Entrega**

**Nome do Repositório:**
```
desafio-dev-pleno-2025-[seu-nome-sobrenome]
```

**O que entregar:**
- [ ] Código fonte completo e funcional
- [ ] Scripts de banco de dados (schema + seeds)
- [ ] README.md completo
- [ ] ARCHITECTURE.md com justificativas
- [ ] Documentação de API
- [ ] Material para apresentação (slides/diagramas)

**Como entregar:**
- Repositório Git público (GitHub, GitLab, Bitbucket)
- Enviar link do repositório + disponibilidade para apresentação

---

## ⚠️ **IMPORTANTE: Expectativas para Nível Pleno**

Este desafio avalia não apenas sua capacidade de **implementar**, mas também de:

### **O que esperamos de um desenvolvedor pleno:**

✅ **Autonomia Total**
- Tomar decisões técnicas fundamentadas sem supervisão
- Identificar e resolver ambiguidades por conta própria
- Escolher a melhor abordagem entre várias opções

✅ **Visão Arquitetural**
- Pensar na estrutura geral antes de codificar
- Considerar manutenibilidade e escalabilidade
- Documentar o "porquê" das decisões, não apenas o "como"

✅ **Consciência de Trade-offs**
- Entender que toda decisão técnica tem prós e contras
- Explicar claramente por que escolheu A em vez de B
- Reconhecer limitações da sua solução

✅ **Código Profissional**
- Código que outros desenvolvedores conseguem manter
- Tratamento robusto de erros
- Validações em múltiplas camadas

✅ **Pensamento Crítico**
- Questionar requisitos quando necessário
- Propor melhorias além do solicitado
- Antecipar problemas e edge cases

### **Sobre uso de IA:**

**✅ Uso Aceitável:**
- Consultar sintaxe específica
- Revisar pequenos trechos de código
- Esclarecer conceitos
- Debug pontual

**❌ Uso Inaceitável:**
- Pedir para IA gerar sistema completo
- Copiar código sem entender
- Delegar resolução de problemas principais
- Não conseguir explicar decisões tomadas

**Lembre-se:** Na apresentação técnica, você precisará explicar **por que** tomou cada decisão. Se não souber justificar, ficará evidente que não foi você quem pensou na solução.

---

## 🚀 **Dicas para Sucesso**

1. **Planeje antes de codificar**
   - Desenhe a arquitetura no papel primeiro
   - Modele o banco de dados com cuidado
   - Pense no algoritmo de BOM antes de implementar

2. **Comece pelo core**
   - Implemente primeiro a explosão de BOM
   - Depois adicione fornecedores e lotes mínimos
   - Deixe a interface por último

3. **Documente enquanto desenvolve**
   - Anote decisões importantes durante o desenvolvimento
   - Escreva o ARCHITECTURE.md progressivamente
   - Não deixe documentação para o final

4. **Teste cenários complexos**
   - BOM com 3+ níveis de profundidade
   - Múltiplos fornecedores para mesmo componente
   - Lotes mínimos que aumentam significativamente a compra

5. **Prepare a apresentação com antecedência**
   - Crie diagramas visuais claros
   - Prepare cenário de demonstração que funcione
   - Ensaie explicando suas decisões

6. **Seja honesto sobre limitações**
   - É melhor reconhecer uma limitação e explicar como resolveria
   - Mostre que você pensou além do que implementou

7. **Gerencie o tempo**
   - Dia 1-2: Arquitetura, modelagem, BOM básico
   - Dia 3: Fornecedores, lote mínimo, lead time
   - Dia 4: Frontend, exportação, integração
   - Dia 5: Testes, documentação, apresentação

---

## 📞 **Suporte**

Em caso de dúvidas sobre **requisitos** ou **ambiguidades na especificação**, entre em contato. 

Dúvidas sobre **como implementar** ou **problemas técnicos** fazem parte do desafio e devem ser resolvidas de forma autônoma.

---

**Boa sorte! Estamos ansiosos para ver sua solução e ouvir suas decisões técnicas! 🛠️**