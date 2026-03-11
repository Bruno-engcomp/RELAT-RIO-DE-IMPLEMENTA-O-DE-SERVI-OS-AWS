# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 11 de março de 2026  
**Empresa:** Abstergo Industries  
**Responsável:** Bruno Almeida

---

## 1. Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **[Seu Nome]**. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos e a otimização da eficiência operacional da infraestrutura em nuvem.

## 2. Descrição do Projeto
O projeto de implementação foi dividido em 3 etapas estratégicas, focadas em visibilidade de gastos, automação de recursos e otimização de armazenamento. A seguir, as etapas detalhadas:

### Etapa 1: AWS Cost Explorer
* **Foco da ferramenta:** Visibilidade e análise de faturamento.
* **Caso de uso:** Implementado para identificar instâncias subutilizadas e visualizar padrões de gastos históricos. A ferramenta permitiu o desligamento de recursos ociosos que geravam custos desnecessários sem entregar valor operacional.

### Etapa 2: Amazon S3 Intelligent-Tiering
* **Foco da ferramenta:** Otimização automática de custos de armazenamento.
* **Caso de uso:** Configurado para mover automaticamente dados que não são acessados frequentemente para camadas de menor custo (Archive). Isso reduz a fatura de storage de forma dinâmica, sem comprometer a disponibilidade dos arquivos quando necessários.

### Etapa 3: AWS Instance Scheduler
* **Foco da ferramenta:** Automação e gerenciamento de instâncias.
* **Caso de uso:** Aplicado para programar o início e a interrupção de instâncias EC2 e RDS fora do horário comercial. Com essa automação, a empresa deixa de pagar por recursos de desenvolvimento e teste durante noites e fins de semana.

---

## 3. Conclusão
A implementação das ferramentas na empresa **Abstergo Industries** tem como resultado esperado a **redução imediata de gastos operacionais e a automação do ciclo de vida dos recursos**, o que aumentará significativamente a eficiência e a lucratividade. Recomenda-se a continuidade do monitoramento através do AWS Budgets e a exploração de instâncias *Spot* para futuras otimizações.

## 4. Anexos
* [ ] Planilha de projeção de economia mensal (ROI).
* [ ] Manual de configuração de tags de custo.
* [ ] Relatório de análise do AWS Trusted Advisor.

---

**Assinatura do Responsável pelo Projeto:**

__________________________________________  
**Bruno Almeida**
