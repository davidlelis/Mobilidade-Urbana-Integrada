```mermaid
flowchart TD
    A([Início]) --> B[Tela inicial]
    B --> C{Possui cadastro?}

    C -->|Não| D[Tela de cadastro]
    D --> E[Informar nome, e-mail e senha]
    E --> F{Dados válidos e e-mail único?}
    F -->|Não| D
    F -->|Sim| G[Conta criada]
    G --> H[Tela de login]

    C -->|Sim| H
    H --> I[Informar e-mail e senha]
    I --> J{Credenciais válidas?}
    J -->|Não| H
    J -->|Sim| K[Área principal - Buscar deslocamento]

    K --> L[Informar origem]
    L --> M{Usar localização atual?}
    M -->|Sim| N{Permissão concedida?}
    N -->|Sim| O[Obter localização atual]
    N -->|Não| P[Digitar origem manualmente]
    M -->|Não| P
    O --> Q[Informar destino]
    P --> Q

    Q --> R[Selecionar modalidades]
    R --> S[Considerar saída imediata]
    S --> T{Origem e destino válidos?}

    T -->|Não| U[Exibir erro e solicitar correção]
    U --> L

    T -->|Sim| V{Locais ambíguos?}
    V -->|Sim| W[Apresentar opções de localização]
    W --> X[Confirmar localização]
    X --> Y{Origem e destino diferentes e na RMBH?}
    V -->|Não| Y

    Y -->|Não| U
    Y -->|Sim| Z[Solicitar busca de rotas]

    Z --> AA[Consultar serviço de mapas e rotas]
    Z --> AB[Consultar serviço de transporte]
    Z --> AC[Consultar serviço meteorológico]

    AA --> AD[Consolidar alternativas]
    AB --> AD
    AC --> AD

    AA --> AE{Serviço de rotas indisponível?}
    AE -->|Sim| AF{Há rotas armazenadas válidas até 24h?}
    AF -->|Sim| AG[Utilizar rotas armazenadas e avisar desatualização]
    AF -->|Não| AH[Identificar indisponibilidade]
    AG --> AD
    AH --> AD

    AB --> AD
    AC --> AD

    AD --> AI{Existem alternativas?}
    AI -->|Não| AJ[Informar ausência de alternativas]
    AJ --> AK[Orientar revisão dos parâmetros]
    AK --> K

    AI -->|Sim| AL[Exibir alternativas disponíveis]
    AL --> AM[Exibir modalidades, duração e distância]
    AM --> AN[Exibir dados de transporte e meteorologia]
    AN --> AO{Selecionar critério de comparação?}

    AO -->|Sim| AP[Escolher um critério]
    AP --> AQ[Ordenar alternativas]
    AO -->|Não| AR[Manter ordem sem critério específico]
    AQ --> AS[Consultar alternativas]
    AR --> AS

    AS --> AT[Selecionar uma alternativa]
    AT --> AU[Visualizar detalhes]
    AT --> AV[Visualizar rota no mapa]
    AU --> AW[Consultar trechos, duração e custos disponíveis]
    AV --> AW
    AW --> AX([Usuário escolhe a alternativa])
