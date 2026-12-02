# Auditando Requisitos — Sistema Supervisório (Terminal / CLI)

Protótipo em Java desenvolvido **exclusivamente para execução via terminal (CLI)**. O projeto valida a lógica de funcionamento, telemetria e regras de segurança de uma célula robótica de separação de peças, servindo como base para auditoria de requisitos.

---

##  O que foi implementado (`Main.java`)

- **Monitoramento de Estado:** Status do robô, programa habilitado/desabilitado e status de comunicação.
- **Indicadores de Produção:** Total de peças processadas, separação por cor (Vermelhas e Azuis), tempo de ciclo, taxa de acerto, OEE e disponibilidade mecânica.
- **Segurança (Intertravamento):** Bloqueio de produção caso a **Parada de Emergência** esteja acionada ou a comunicação esteja offline.
- **Logs no Console:** Registro de eventos e ações com horário atual (`HH:mm:ss`).

---



## Como Executar

```bash
git clone [https://github.com/fernandaafaria/Auditando_Requisitos.git](https://github.com/fernandaafaria/Auditando_Requisitos.git)
cd Auditando_Requisitos
javac Main.java
java Main
```

---

### Requisitos Funcionais (RF)

| ID | Requisito | Descrição | Prioridade | No Terminal (CLI) |
| :--- | :--- | :--- | :---: | :--- |
| **RF-01** | Botão de Parada de Emergência | Disponibilizar interrupção imediata da célula robótica. | Alta | Implementado (Menu e bloqueio) |
| **RF-02** | Exibição do Status do Robô | Exibir o estado atual de operação do robô (ex: "Rampa 3 em execução"). | Alta | Implementado |
| **RF-03** | Status do Programa | Indicar se o programa de controle está "Habilitado" ou "Desabilitado". | Alta | Implementado |
| **RF-04** | Status da Comunicação | Mostrar o estado da conexão com a célula robótica ("Online" / "Offline"). | Alta | Implementado |
| **RF-05** | Contador de Peças Processadas | Exibir em tempo real a quantidade total de peças processadas (ex: 1.257 peças). | Alta | Implementado |
| **RF-06** | Medição do Tempo de Ciclo | Calcular e exibir o tempo de ciclo em segundos por peça (ex: 4.2 seg). | Alta | Implementado |
| **RF-07** | Indicador de Taxa de Acerto | Apresentar a taxa percentual de acerto da separação por cor (ex: 98.5%). | Média | Implementado |
| **RF-08** | Visualização de Câmera/Vídeo | Exibir o streaming de vídeo ao vivo da câmera (`CAM-01`). | Alta | Adaptado (status em texto) |
| **RF-09** | Indicador de Gravação de Vídeo | Mostrar sinalizador de gravação (`REC`) da câmera. | Baixa | Implementado (`[REC]`) |
| **RF-10** | Status de Processamento da Câmera | Exibir o status da visão computacional (ex: "Processando"). | Média | Implementado |
| **RF-11** | Registro de Logs em Tempo Real | Listar eventos em ordem cronológica com timestamp e ação executada. | Alta | Implementado |
| **RF-12** | Monitoramento da Eficiência / OEE | Exibir o indicador OEE da célula robótica em percentual (ex: 85%). | Média | Implementado |
| **RF-13** | Métricas de Disponibilidade Mecânica | Calcular e exibir a porcentagem de disponibilidade mecânica do robô. | Média | Implementado |
| **RF-14** | Painel de Monitoramento de Peças | Acompanhar a contagem e distribuição de peças por cor separada. | Alta | Implementado |
| **RF-15** | Navegação por Sidebar | Permitir navegação entre os módulos do sistema. | Alta | Adaptado (menu numérico) |
| **RF-16** | Identificação e Logotipo da Instituição | Exibir logotipo SENAI e título no cabeçalho web. | Baixa | Não aplicável (sem GUI) |
| **RF-17** | Relógio do Sistema | Exibir a hora atualizada em tempo real (ex: `17:37:47`). | Baixa | Implementado nos logs |
| **RF-18** | Central de Notificações | Disponibilizar ícone de sino para alertas na barra superior. | Média | Não aplicável (sem GUI) |
| **RF-19** | Perfil do Usuário e Logout | Exibir usuário logado e opção de encerrar a sessão ("Sair"). | Média | Implementado (opção Sair) |

---

### Requisitos Não Funcionais (RNF)

| ID | Requisito | Descrição | Prioridade | No Terminal (CLI) |
| :--- | :--- | :--- | :---: | :--- |
| **RNF-01** | Interface no Modo Escuro | *(Usabilidade)* Interface web em Dark Mode para reduzir fadiga visual. | Média | Escopo Web |
| **RNF-02** | Latência do Video Streaming | *(Desempenho)* Transmissão da câmera (`CAM-01`) com latência inferior a 200 ms. | Alta | Escopo Web |
| **RNF-03** | Atualização de Telemetria | *(Desempenho)* Atualização das métricas em tela em menos de 100 ms via WebSocket/MQTT. | Alta | Escopo Web |
| **RNF-04** | Destaque Visual para Emergência | *(Usabilidade / Segurança)* Botão de parada em vermelho de alto contraste. | Alta | Escopo Web |
| **RNF-05** | Responsividade da GUI | *(Usabilidade)* Layout organizado em resoluções Full HD (`1920x1080`) e superiores. | Média | Escopo Web |
| **RNF-06** | Disponibilidade do Web App | *(Confiabilidade)* Disponibilidade operacional (Uptime) de no mínimo 99,5%. | Alta | Escopo Web |
| **RNF-07** | Arquitetura Web | *(Portabilidade)* Acesso via navegadores modernos sem plugins proprietários. | Alta | Escopo Web |
| **RNF-08** | Codificação Visual por Cores | *(Usabilidade)* Padrão de cores nos status (Verde, Azul, Vermelho). | Média | Adaptado em texto |
| **RNF-09** | Persistência de Logs | *(Segurança / Dados)* Armazenamento dos logs em banco de dados para auditoria. | Alta | Escopo Web (memória no CLI) |
| **RNF-10** | Controle de Acesso Baseado em Perfis | *(Segurança)* Restrição de acesso conforme nível de permissão do usuário. | Alta | Escopo Web |
| **RNF-11** | Tempo de Resposta da Emergência | *(Tempo Real / Segurança)* Envio do comando de parada ao CLP/robô em menos de 20 ms. | Alta | Escopo Web / Hardware |
