# 🚀 Caderno Temático - Deployments Modernos com Docker, Traefik e Blue/Green usando NotebookLM

## 📖 Introdução

Este projeto foi desenvolvido como parte do desafio da DIO utilizando o NotebookLM como ferramenta de apoio à aprendizagem ativa e organização do conhecimento técnico.

O objetivo principal foi estudar estratégias modernas de infraestrutura e deployment focadas em:

- Docker
- Multi-Stage Builds
- Node.js com Prisma
- Traefik Proxy
- Blue/Green Deployments
- Balanceamento de carga
- Kubernetes
- Deployments sem downtime

Durante os estudos foram utilizados materiais técnicos, documentação oficial e prompts estratégicos para aprofundar conceitos de DevOps e arquiteturas cloud-native.

---

# 🎯 Objetivos de Estudo

- Entender estratégias de Blue/Green Deployment
- Aprender como o Traefik realiza roteamento e balanceamento de carga
- Compreender as vantagens e limitações de imagens Alpine no Docker
- Estudar Multi-Stage Builds para otimização de containers
- Comparar ferramentas modernas de deployment em 2025
- Consolidar conceitos de infraestrutura moderna utilizando IA como apoio educacional

---

# 📚 Fontes Utilizadas

## Documentações Oficiais

1. Docker Docs  
https://docs.docker.com/

2. Traefik Documentation  
https://doc.traefik.io/traefik/

3. Prisma Documentation  
https://www.prisma.io/docs/

4. Argo Rollouts  
https://argo-rollouts.readthedocs.io/

5. Octopus Deploy Blue/Green Deployments  
https://octopus.com/docs/deployments/patterns/blue-green-deployments

6. GitLab CI/CD Documentation  
https://docs.gitlab.com/ee/ci/

7. AWS CodeDeploy  
https://docs.aws.amazon.com/codedeploy/

---

# 🧠 Perguntas Estratégicas Utilizadas no NotebookLM

Durante os estudos foram utilizados prompts específicos para explorar os materiais carregados no NotebookLM.

## Prompts Utilizados

- Quais são as melhores ferramentas para implementações Blue/Green em 2025?
- Como escolher a estratégia de balanceamento de carga ideal no Traefik?
- Quais as principais mudanças ao migrar do Traefik v2 para v3?
- Quais as vantagens de usar imagens Alpine para Node.js?
- Existem incompatibilidades ao usar Alpine?
- Como usar Multi-Stage Builds para reduzir o tamanho da imagem?
- Por que usar Multi-Stage Build se os arquivos ainda são copiados da fase anterior?
- Como o Traefik pode ajudar em deploys sem downtime?
- Quais estratégias de rollback são mais utilizadas?
- Como o Prisma funciona dentro de containers Docker?

---

# ⚠️ Troubleshooting e Aprendizados ("Cicatrizes")

Durante os testes e estudos, alguns desafios e observações importantes foram identificados.

## Problemas Encontrados

### 1. Alpine Linux e incompatibilidade com glibc

O Alpine utiliza a biblioteca `musl libc` ao invés da `glibc`, o que pode gerar incompatibilidade com binários pré-compilados.

### 2. Builds mais lentos em alguns cenários

Pacotes Node.js com dependências nativas precisam ser compilados manualmente no Alpine utilizando:

- python
- make
- g++

Isso pode aumentar significativamente o tempo de build.

### 3. Multi-Stage Build não reduz apenas tamanho

Inicialmente parecia redundante copiar arquivos da fase builder para runner.

Após os estudos ficou claro que o principal benefício é:

- isolamento;
- segurança;
- limpeza da imagem final;
- remoção de dependências desnecessárias;
- eliminação do código-fonte original.

### 4. Migração do Traefik v2 para v3

A mudança exige atenção devido a:

- alterações na sintaxe de roteamento;
- mudanças em middlewares;
- novas regras de configuração;
- adaptação de labels Docker.

### 5. Health Checks são fundamentais

Deployments Blue/Green dependem fortemente de verificações automáticas de saúde para evitar troca de tráfego para versões instáveis.

---

# 📘 Miniguia de Estudo

# 🔵 O que é Blue/Green Deployment?

Blue/Green Deployment é uma estratégia de implantação que utiliza dois ambientes idênticos:

- 🔵 Blue → versão atual em produção
- 🟢 Green → nova versão da aplicação

A nova versão é implantada no ambiente Green e testada antes da troca definitiva de tráfego.

## Benefícios

- Zero downtime
- Rollback rápido
- Maior segurança em releases
- Menor risco de falhas em produção

---

# ⚖️ Estratégias de Balanceamento de Carga no Traefik

## Weighted Round Robin (WRR)

Distribui o tráfego baseado em pesos definidos.

Exemplo:
- 80% → Blue
- 20% → Green

Muito utilizado em rollout gradual.

---

## Least-Time

Envia requisições para o servidor com menor tempo de resposta.

Ideal para ambientes heterogêneos.

---

## Power of Two Choices

Seleciona dois servidores aleatórios e escolhe o menos carregado.

Excelente equilíbrio entre:
- simplicidade;
- performance;
- eficiência.

---

# 🐳 Multi-Stage Builds

Multi-Stage Builds permitem separar:

1. Ambiente de build
2. Ambiente final de execução

## Fase Builder

Responsável por:
- instalar dependências;
- compilar código;
- gerar artefatos;
- executar Prisma Generate.

## Fase Runner

Contém apenas:
- aplicação compilada;
- dependências necessárias;
- arquivos essenciais.

---

# ✅ Benefícios do Multi-Stage Build

- imagens menores;
- mais segurança;
- menor superfície de ataque;
- builds organizados;
- melhor performance;
- redução de lixo na imagem final.

---

# 🏔️ Alpine Linux no Node.js

## Vantagens

- imagem extremamente leve;
- menos consumo de armazenamento;
- downloads mais rápidos;
- menor superfície de ataque.

## Desvantagens

- incompatibilidade com glibc;
- compilação manual de bibliotecas;
- ausência de ferramentas padrão;
- possíveis problemas específicos de DNS.

---

# 🔀 Ferramentas Modernas de Blue/Green Deployment em 2025

| Ferramenta | Função |
|---|---|
| Argo Rollouts | Deploys avançados no Kubernetes |
| Flagger | Progressive Delivery |
| Octopus Deploy | Gerenciamento avançado de releases |
| GitLab CI/CD | Pipelines e deploys automatizados |
| CircleCI | Releases e rollback automatizados |
| AWS CodeDeploy | Deploys em EC2, Lambda e ECS |
| Traefik Proxy | Proxy reverso e roteamento de tráfego |

---

# 🌐 Papel do Traefik nos Deployments

O Traefik atua como:

- Reverse Proxy
- Load Balancer
- Gateway de entrada

Ele permite:
- troca gradual de tráfego;
- deploys sem downtime;
- health checks automáticos;
- rollback rápido;
- integração com Docker e Kubernetes.

---

# 📖 Glossário

| Conceito | Definição |
|---|---|
| Blue/Green Deployment | Estratégia de deploy sem downtime |
| Reverse Proxy | Intermediador de requisições |
| Load Balancer | Distribuidor de tráfego |
| Multi-Stage Build | Docker build dividido em fases |
| Prisma | ORM para Node.js |
| Traefik | Proxy reverso cloud-native |
| Canary Deployment | Liberação gradual de versões |
| Rollback | Retorno para versão anterior |
| Kubernetes | Orquestrador de containers |
| Health Check | Verificação de saúde da aplicação |

---

# 💡 Prompts Reutilizáveis

## Prompts para Revisão Técnica

- Explique este conceito como um arquiteto cloud.
- Gere um resumo técnico avançado.
- Compare as soluções mais usadas em produção.
- Liste vantagens e desvantagens.
- Explique como implementar em Kubernetes.
- Gere um roadmap de aprendizado sobre este tema.
- Explique o fluxo completo de um deployment Blue/Green.
- Como implementar rollback automático?
- Quais métricas devem ser monitoradas em deploys progressivos?

---

# 🛠️ Tecnologias Estudadas

- Docker
- Docker Swarm
- Kubernetes
- Node.js
- Prisma ORM
- Traefik Proxy
- GitLab CI/CD
- Argo Rollouts
- AWS CodeDeploy

---

# 📈 Resultados Obtidos

Com os estudos realizados foi possível:

- compreender arquiteturas modernas de deployment;
- aprender conceitos avançados de DevOps;
- entender estratégias de alta disponibilidade;
- estudar deploys sem downtime;
- utilizar IA como ferramenta ativa de aprendizagem;
- organizar conhecimento técnico de forma estruturada.

---

# 🤖 Uso do NotebookLM

O NotebookLM foi utilizado para:

- centralizar documentação técnica;
- realizar consultas contextualizadas;
- gerar resumos;
- validar entendimento técnico;
- comparar soluções de infraestrutura;
- acelerar o aprendizado.

---

# 📌 Conclusão

Este projeto demonstrou como ferramentas de Inteligência Artificial podem ser utilizadas para acelerar estudos técnicos complexos de forma organizada e eficiente.

Além do aprendizado sobre Docker, Traefik e estratégias modernas de deployment, o projeto também reforçou a importância da documentação, troubleshooting e pensamento crítico durante o processo de aprendizagem.

---

# 🔗 Autor

Projeto desenvolvido para o desafio da DIO utilizando NotebookLM e GitHub como apoio à documentação e construção de portfólio técnico.
