# PRD - Photo Report Workflow
## Product Requirements Document

**Data de Criação:** 04 de Junho de 2026  
**Status:** In Development  
**Versão:** 1.0

---

## 1. Executive Summary

A aplicação **Photo Report Workflow** é uma ferramenta desktop profissional para criar relatórios fotográficos estruturados de visitas institucionais. Seu objetivo principal é gerar relatórios de alta qualidade que servem como análise para gestores e subsidiam a tomada de decisão nas instituições de saúde.

O produto permite que equipes criem relatórios fotográficos organizados por setores/ambientes, com informações-chave e fotos adequadamente formatadas para impressão em folha A4, em formato Word (editável) ou PDF.

---

## 2. Product Overview

### 2.1 Visão do Produto
Simplificar e profissionalizar o processo de geração de relatórios fotográficos de visitas institucionais, permitindo que múltiplos usuários criem, editem e gerenciem relatórios de forma colaborativa, com histórico persistente e layout consistente.

### 2.2 Objetivo Principal
Criar relatórios fotográficos profissionais de visitas institucionais servindo como análise para gestores e tomada de decisão.

---

## 3. Target Users

- **Usuários Criadores:** 4 pessoas do mesmo setor que criam e editam relatórios
  - Responsáveis por selecionar fotos, preencher informações e gerar documentos
  - Usam a aplicação no Windows
  - Acessam uma pasta de rede compartilhada para salvar dados
  
- **Visualizadores:** Gestores que consultam os relatórios finais (Word/PDF)
  - Apenas leem os documentos, sem usar a aplicação

---

## 4. Key Features

1. **Criação de Relatórios**
   - Interface intuitiva para criar novos relatórios
   - Preenchimento de metadados (data, horário, nomes, observações)

2. **Gerenciamento de Setores**
   - Autocomplete com setores já utilizados
   - Criação de novos setores que são salvos automaticamente
   - Adição ilimitada de setores por relatório

3. **Gerenciamento de Fotos**
   - Upload manual com seletor de arquivo Windows
   - Suporte a drag-and-drop
   - Reordenação de fotos (arrastar)
   - Exclusão individual de fotos
   - Suporta múltiplas fotos por setor (sem limite hard)

4. **Configurações Persistentes**
   - Salvar cabeçalho e rodapé (padrão da empresa)
   - Salvar banco de setores utilizados
   - Permitir edição de cabeçalho/rodapé a cada novo relatório

5. **Geração de Documentos**
   - Exportar em Word (.docx) - editável
   - Exportar em PDF
   - Layout adaptativo para A4
   - Múltiplas páginas conforme necessário
   - Tratamento automático de fotos em portrait e landscape

6. **Histórico de Relatórios**
   - Visualizar lista de todos os relatórios criados (por todos os 4 usuários)
   - Filtrar por nome da unidade
   - Editar relatório existente (salvar como novo)
   - Deletar relatório com confirmação

7. **Compartilhamento de Dados**
   - Banco de dados centralizado em pasta de rede (acessível aos 4 usuários)
   - Histórico sincronizado entre todos os usuários

---

## 5. Functional Requirements

### 5.1 Campos Obrigatórios do Relatório

| Campo | Tipo | Obrigatório | Observações |
|-------|------|-------------|------------|
| Data da Visita | Data | Sim | Deve ser preenchida |
| Horário Início | Hora | Não | Se vazio, não aparece no relatório |
| Horário Fim | Hora | Não | Se vazio, não aparece no relatório |
| Nomes dos Visitantes | Texto | Sim | Campo livre para digitação |
| Cabeçalho | Texto | Não | Persistente entre relatórios |
| Rodapé | Texto | Não | Persistente entre relatórios |
| Observações por Setor | Texto | Não | Se vazio, não aparece no relatório |

### 5.2 Estrutura do Relatório

```
┌─────────────────────────────┐
│     CABEÇALHO (opcional)    │
├─────────────────────────────┤
│ Data: XX/XX/XXXX            │
│ Horário: XX:XX - XX:XX      │
│ Visitantes: [Nomes]         │
├─────────────────────────────┤
│ SETOR 1                     │
│ [Fotos lado-a-lado A4]      │
│ Observação: [texto]         │
│                             │
│ SETOR 2                     │
│ [Fotos lado-a-lado A4]      │
│ Observação: [texto]         │
│                             │
│ [Múltiplas páginas...]      │
├─────────────────────────────┤
│     RODAPÉ (opcional)       │
└─────────────────────────────┘
```

### 5.3 Formato de Fotos

- **Tamanho máximo:** 10 MB por foto
- **Formatos aceitos:** JPG, PNG
- **Orientação:** Portrait e Landscape (aplicação se adapta)
- **Dimensionamento:** Adaptativo para A4 sem deixar fotos muito pequenas
- **Aviso:** Se foto muito grande/resolução alta, avisar sobre possível desconfiguração e redimensionar automaticamente
- **Layout:** Múltiplas fotos lado-a-lado (distribuição automática conforme quantidade de fotos)

### 5.4 Banco de Dados

- **Armazenamento:** SQLite (pode ser no OneDrive)
- **Localização:** Pasta de rede compartilhada
- **Acesso:** 4 usuários simultâneos
- **Dados Persistentes:**
  - Lista de setores utilizados
  - Cabeçalho e rodapé últimos
  - Histórico completo de relatórios criados
  - Metadados de cada relatório (data, criador, data criação, etc)

---

## 6. User Experience & Behavior

### 6.1 Workflow de Criação de Relatório

1. **Iniciar Novo Relatório**
   - Usuário abre a aplicação
   - Clica em "Novo Relatório"
   - Formulário pré-preenchido com último cabeçalho/rodapé usado

2. **Preencher Informações Básicas**
   - Data da visita (obrigatório)
   - Horário início (opcional)
   - Horário fim (opcional)
   - Nomes dos visitantes
   - Cabeçalho (com opção de editar)
   - Rodapé (com opção de editar)

3. **Adicionar Setores e Fotos**
   - Para cada setor:
     a. Digita nome do setor
     b. Autocomplete sugere setores anteriores
     c. Escolhe existente ou cria novo (novo é salvo automaticamente)
     d. Clica "Adicionar Fotos"
     e. Abre seletor de arquivo Windows ou arrasta fotos
     f. Fotos aparecem em miniatura
     g. Pode reordenar (drag-drop) ou deletar individual
     h. Pode adicionar observação para o setor (opcional)

4. **Gerar Relatório**
   - Clica "Gerar Relatório"
   - Escolhe formato: Word ou PDF
   - Aplicação valida dados
   - Usuário escolhe local e nome do arquivo para salvar
   - Arquivo é baixado

5. **Salvar no Histórico**
   - Relatório é automaticamente salvo no banco de dados central
   - Fica disponível para edição/exclusão posterior

### 6.2 Comportamentos de Validação

| Ação | Comportamento |
|------|---------------|
| Tentar gerar sem fotos | Alerta: "Adicione pelo menos uma foto" |
| Setor com nome vazio | Permitido (fica em branco) |
| Gerar sem data | Bloqueado (data obrigatória) |
| Gerar sem horário | Permitido (campo opcional, não aparece) |
| Fechar sem salvar | Aviso: "Você vai perder as alterações" |
| Adicionar foto > 10MB | Aviso + redimensionamento automático |
| Adicionar arquivo não JPG/PNG | Rejeitado |

### 6.3 Edição de Relatório Existente

- Usuário abre um relatório do histórico
- Faz alterações (adiciona/remove setores, fotos, etc)
- Clica "Salvar"
- Opção: **Salvar como Novo** (cria novo registro) ou **Sobrescrever** (atualiza existente)
- **Recomendação:** Padrão "Salvar como Novo" para não perder histórico

### 6.4 Exclusão de Relatório

- Usuário seleciona relatório no histórico
- Clica "Deletar"
- Confirmação: "Tem certeza que deseja deletar este relatório? Esta ação não pode ser desfeita."
- Se confirmar, relatório é removido do banco de dados

### 6.5 Filtros de Histórico

- Busca/filtro por **nome da unidade** (campo de busca em tempo real)
- Exibe lista ordenada por data (mais recentes primeiro)
- Mostra informações: nome da unidade, data, horário, criador

---

## 7. Technical Specifications

### 7.1 Arquitetura

- **Frontend:** Electron + React
- **Backend:** Python FastAPI (geração de documentos)
- **Database:** SQLite (compartilhado em pasta de rede)
- **Geração de Docs:** 
  - Word: python-docx
  - PDF: WeasyPrint
- **Armazenamento:** Pasta de rede compartilhada (OneDrive ou servidor da empresa)

### 7.2 Plataforma

- **Sistema Operacional:** Windows
- **Modo:** Offline (sem dependência de internet para funcionalidade core)
- **Sincronização:** Banco de dados SQLite na pasta de rede
- **Instalação:** Executável único (.exe)

### 7.3 Requisitos de Performance

- Máxima performance dentro das circunstâncias técnicas
- Geração de relatório com ~20 fotos: rápido o possível
- Carregamento do histórico: instantâneo

### 7.4 Interface

- **Idioma:** Português do Brasil
- **Design:** Moderno, limpo, corporativo
- **Cores:** Azul marinho e azul claro (padrão SUS)
- **Responsividade:** Adaptável a diferentes tamanhos de tela/monitor
- **Tema:** Escuro ou claro (a definir conforme design)

---

## 8. Out of Scope

As seguintes funcionalidades **NÃO fazem parte** deste MVP:

- ❌ **Controle de Permissões:** Sem autenticação ou permissões diferenciadas por usuário
- ❌ **Integrações com Sistemas Externos:** Sem conexão com ERP, SAP, sistemas hospitalares, etc
- ❌ **Comentários/Anotações Colaborativas:** Sem sistema de discussão ou feedback entre usuários
- ❌ **Compartilhamento Direto:** Sem envio automático por email
- ❌ **Edição de Fotos:** Sem cortar, rotacionar, aplicar filtros
- ❌ **Assinatura Digital:** Sem certificação ou assinatura eletrônica
- ❌ **Controle de Versões Detalhado:** Sem rastreamento de alterações linha-por-linha
- ❌ **Sincronização em Tempo Real:** Sem live updates entre usuários

**Nota:** Futuras versões podem incluir algumas dessas funcionalidades conforme necessário.

---

## 9. Data & Persistence

### 9.1 Estrutura de Dados

```
Relatórios
├── id (UUID)
├── nome_unidade (String)
├── data_visita (Date)
├── horario_inicio (Time, nullable)
├── horario_fim (Time, nullable)
├── nomes_visitantes (String)
├── cabecalho (String, nullable)
├── rodape (String, nullable)
├── setores (List[Setor])
│   ├── id (UUID)
│   ├── nome (String)
│   ├── fotos (List[Foto])
│   │   ├── caminho (String)
│   │   ├── ordem (Int)
│   │   └── nome_arquivo (String)
│   └── observacao (String, nullable)
├── criado_por (String)
├── data_criacao (DateTime)
└── data_atualizacao (DateTime)

Configurações
├── cabecalho_padrao (String)
├── rodape_padrao (String)
└── setores_historico (List[String])
```

### 9.2 Backup & Segurança

- **Backup:** Sincronização automática do SQLite via OneDrive
- **Acesso:** 4 usuários na mesma pasta de rede
- **Concorrência:** SQLite gerencia locks automáticos

---

## 10. Constraints

- **Offline First:** Aplicação roda completamente offline, sem conexão de internet necessária
- **Pasta de Rede:** Banco de dados centralizado em pasta compartilhada (OneDrive ou servidor)
- **Limite de Fotos:** Até 10 MB por arquivo individual, formatos JPG/PNG
- **Papel:** Relatórios sempre em formato A4
- **Múltiplas Páginas:** Conforme necessário para acomodar todas as fotos
- **Sem Limite de Setores:** Quantidade ilimitada de setores por relatório
- **Sem Limite de Fotos:** Quantidade ilimitada de fotos por relatório (exceto limite técnico de memória)

---

## 11. Success Metrics

- ✅ Usuários conseguem criar relatório em < 5 minutos (após familiarização)
- ✅ Relatórios gerados em Word/PDF com layout consistente
- ✅ Histórico acessível e filtrável por todos os usuários
- ✅ Fotos se adaptam automaticamente ao A4 sem perder qualidade visual
- ✅ Zero dados perdidos entre sessões (persistência confiável)
- ✅ Aplicação roda offline sem erros
- ✅ Interface compreensível sem documentação adicional

---

## 12. Future Enhancements (Out of MVP)

- Sistema de permissões por usuário
- Integração com sistemas de saúde (importação de dados)
- Assinatura digital dos relatórios
- Revisão/aprovação antes de gerar
- Rascunhos automáticos
- Exporte em outros formatos (PPT, DOCX avançado)
- Estatísticas e analytics de relatórios
- Integração com câmera de dispositivos móveis

---

## 13. Approval & Sign-Off

| Função | Nome | Data | Assinatura |
|--------|------|------|-----------|
| Product Owner | Renata Joliveira | 04/06/2026 | _____ |
| Tech Lead | Claude Code | 04/06/2026 | _____ |

---

**Fim do Documento**
