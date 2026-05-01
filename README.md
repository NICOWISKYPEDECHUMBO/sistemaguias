# Processador de Guias Médicas

Sistema para processamento e análise de guias médicas com geração de mini-tickets e resumos.

## 🚀 Como usar

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm run dev
```

O servidor será iniciado em `http://localhost:3000`

### Build para produção

```bash
npm run build
```

Os arquivos de produção serão gerados na pasta `dist/`

### Preview da build

```bash
npm run preview
```

## 📋 Funcionalidades

1. **Análise de Guias**: Cole o texto da guia médica e extraia automaticamente os procedimentos
2. **Geração de Mini-tickets**: Crie tickets individuais com cálculo automático de valores
3. **Processamento de Resumos**: Compare com dados de processamento (colagem 12)
4. **Tabela de Valores**: Gerencie valores de exames GEAP e CNEM
   - Adicione novos exames
   - Remova exames existentes
   - Visualize todos os valores cadastrados
5. **Download de Resumos**: Exporte relatórios em formato texto com data

## 🔧 Correções Implementadas

- ✅ Função `adicionarExame()` implementada
- ✅ Função `removerExame()` implementada
- ✅ Função `atualizarTabelaValores()` implementada
- ✅ Carregamento automático da tabela ao iniciar
- ✅ Projeto configurado com Vite

## 📝 Estrutura

```
processador-guias-vite/
├── index.html          # Arquivo principal
├── package.json        # Dependências do projeto
├── vite.config.js      # Configuração do Vite
└── README.md          # Este arquivo
```
