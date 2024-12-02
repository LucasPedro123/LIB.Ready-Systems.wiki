# Estrutura do Repositório

O monorepo é organizado para facilitar a modularidade e o reuso de pacotes.

### Diretórios Principais

- **/packages**: Contém todos os sistemas e pacotes agrupados no monorepo.
   - **/scheduling-system**: Sistema de agendamento com versões web e mobile.
      - **/app-mobile**: Aplicativo React Native.
      - **/app-web**: Sistema web React.
      - **/app-config**: Configurações globais reutilizáveis.
   - **/outro-sistema**: Diretório para futuros sistemas e pacotes.

### Benefícios da Organização

- **Reutilização**: Pacotes como `app-config` podem ser usados em diferentes sistemas.
- **Modularidade**: Novos sistemas podem ser adicionados facilmente.
- **WhiteLabel**: Possibilidade de customização específica para clientes.

Explore os pacotes para mais detalhes.
