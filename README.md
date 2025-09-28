# Desafio 9: Service Trust Portal, Bloqueios e Microsoft Purview – Bootcamp Microsoft Azure AZ-900
Este repositório contém meu nono desafio do bootcamp **Microsoft Azure AZ-900**, oferecido pela **DIO em parceria com a Microsoft**.  

O objetivo deste desafio é consolidar os conhecimentos sobre **organização e segurança de recursos no Azure**, explorando o Service Trust Portal, bloqueios em grupos de recursos e o Microsoft Purview.

## Portal de Confiança do Serviço (Service Trust Portal)  
[Acesse aqui](https://servicetrust.microsoft.com/)  

- **O que é?**  
  É o portal da Microsoft que centraliza informações sobre **segurança, conformidade e privacidade** dos serviços em nuvem da Microsoft, incluindo Azure, Microsoft 365 e outros.  

- **Para que serve?**  
  - Consultar **relatórios de auditoria** independentes (ISO, SOC, GDPR, etc.).  
  - Acessar informações de **conformidade regulatória**.  
  - Visualizar como a Microsoft protege dados e atende às normas internacionais.  
  - Apoiar empresas a entenderem os **controles de segurança** aplicados pela Microsoft.  

- **Importância para a prova AZ-900:**  
  - Saber que este portal é a **fonte oficial de conformidade e segurança**.  
  - A prova pode cobrar **onde encontrar informações sobre privacidade, segurança e regulamentações no Azure** → a resposta é o **Service Trust Portal**.  

## Bloqueio a nível de Grupo de Recursos  

- **Onde configurar:**  
  - Acesse o **Grupo de Recursos**.  
  - Vá até a opção **"Bloqueios"**.  
  - Adicione um bloqueio e escolha o tipo:  
    - **Somente leitura (Read-only):**  
      - Impede alterações no recurso.  
      - Você pode **ler e visualizar** as informações, mas não pode **alterar ou excluir**.  
      - Exemplo: manter um ambiente crítico sem risco de mudanças acidentais.  
    - **Excluir (Delete):**  
      - Permite alterações, mas **impede a exclusão** do recurso ou grupo.  
      - Exemplo: evitar que alguém delete um banco de dados de produção por engano.  

- **Comportamento dos bloqueios:**  
  - Bloqueios aplicados em um **grupo de recursos** se aplicam a **todos os recursos dentro dele**.  
  - Se você **mover um recurso** para outro grupo, o bloqueio definido no grupo original **não vai junto**.  
  - Se o bloqueio está configurado diretamente no recurso, ele permanece.  

## Contas do Microsoft Purview  

- **O que é?**  
  O **Microsoft Purview** é a solução de **governança, conformidade e gerenciamento de dados** da Microsoft.  

- **Principais usos:**  
  - Descobrir e **classificar dados sensíveis** (como informações pessoais, financeiras, médicas, etc.).  
  - Mapear **fluxos de dados** dentro da organização.  
  - Definir **políticas de conformidade** e monitorar riscos.  
  - Criar inventário centralizado de dados (catálogo de dados).  

- **Para a AZ-900:**  
  - Saiba que o Purview está ligado a **compliance e governança de dados**.  
  - Ele é usado para **mapear, classificar e proteger informações sensíveis**.  
