# Relatório de Implementação de Serviços AWS

**Data:** 12/01/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Gabriel Lemes Scaciota  

---

## 1. Introdução

Este relatório apresenta o processo de implementação de serviços em nuvem na empresa **Abstergo Industries**, realizado por **Gabriel Lemes Scaciota**.

O objetivo do projeto foi selecionar e implementar **três serviços da AWS**, com foco na **redução imediata de custos operacionais**, sem comprometer a performance, a escalabilidade e a disponibilidade dos sistemas.

---

## 2. Descrição do Projeto

O projeto de implementação foi dividido em **três etapas**, cada uma com objetivos específicos, conforme descrito a seguir:

---

### Etapa 1 – Armazenamento

- **Nome da ferramenta:** Amazon S3  
- **Foco da ferramenta:** Armazenamento  

**Descrição do caso de uso:**  
O Amazon S3 foi implementado como solução principal de armazenamento de arquivos e backups da empresa. Anteriormente, os dados eram mantidos em discos locais e servidores com alto custo de manutenção e baixa escalabilidade.

Com a adoção do Amazon S3, foi possível eliminar a necessidade de infraestrutura física dedicada, reduzir custos com armazenamento on-premises e adotar o modelo de pagamento sob demanda, no qual se paga apenas pelo volume de dados efetivamente utilizado. Além disso, o uso de classes de armazenamento adequadas possibilitou a otimização de custos conforme o padrão de acesso aos dados.

---

### Etapa 2 – Monitoramento e Otimização

- **Nome da ferramenta:** Amazon CloudWatch  
- **Foco da ferramenta:** Monitoramento e otimização de recursos  

**Descrição do caso de uso:**  
O Amazon CloudWatch foi utilizado para monitorar o uso de recursos computacionais, como CPU, memória e tráfego de rede das instâncias em execução. A partir da análise dessas métricas, foi possível identificar recursos superdimensionados e ajustar o tamanho das instâncias conforme a real demanda da aplicação.

Essa ação resultou na redução de custos com computação, evitando o pagamento por capacidade ociosa e promovendo uma utilização mais eficiente da infraestrutura em nuvem.

---

### Etapa 3 – Automação e Escalabilidade

- **Nome da ferramenta:** Amazon EC2 Auto Scaling  
- **Foco da ferramenta:** Automação e escalabilidade  

**Descrição do caso de uso:**  
O Amazon EC2 Auto Scaling foi implementado para ajustar automaticamente a quantidade de instâncias em execução de acordo com a demanda do sistema. Em períodos de baixo uso, o número de instâncias é reduzido automaticamente; em picos de acesso, novas instâncias são provisionadas.

Essa automação garante alta disponibilidade sem a necessidade de manter servidores ativos de forma contínua, reduzindo significativamente os custos operacionais e aumentando a eficiência do ambiente em nuvem.

---

## 3. Conclusão

A implementação dos serviços AWS na empresa **Abstergo Industries** tem como resultado esperado a **redução significativa dos custos operacionais**, por meio da eliminação de infraestrutura física, da adoção do modelo de pagamento sob demanda e da adequação dos recursos computacionais conforme a real necessidade da aplicação.

Além disso, a solução adotada proporciona **melhoria de desempenho**, **escalabilidade automática** e **maior confiabilidade**, garantindo a continuidade dos serviços mesmo diante de variações de carga.

Essas melhorias contribuem diretamente para o aumento da eficiência operacional e da produtividade, permitindo que a empresa concentre seus esforços em atividades estratégicas, em vez da gestão manual de infraestrutura.

Recomenda-se a continuidade da utilização das soluções implementadas, bem como a avaliação constante de novos serviços e práticas da AWS, com o objetivo de aprimorar continuamente os processos, otimizar custos e acompanhar a evolução tecnológica do ambiente em nuvem.

---

## 4. Anexos

Os seguintes materiais complementam este projeto e fornecem suporte à análise financeira e técnica apresentada:

- 📊 **Dashboard em Excel**  
  Arquivo contendo o dashboard completo de otimização de custos em AWS, com tabelas dinâmicas e gráficos interativos.

- 🖼️ **Imagens do Dashboard**  
  Capturas de tela do dashboard final, disponibilizadas neste repositório para visualização rápida no GitHub.

Esses anexos têm como objetivo facilitar a compreensão do projeto e demonstrar sua aplicação prática em cenários reais de otimização de custos em cloud computing.

---

**Assinatura do Responsável pelo Projeto:**  
**Gabriel Lemes Scaciota**
