# Projeto GitOps na Prática com Kubernetes e ArgoCD

Este projeto documenta a implementação de um fluxo de trabalho GitOps para implantar uma aplicação de microsserviços em um cluster Kubernetes local. A metodologia GitOps utiliza um repositório Git como a única fonte da verdade para o estado desejado do sistema. A ferramenta ArgoCD é usada para garantir que o estado real do cluster Kubernetes espelhe continuamente o que está declarado no repositório.

## Objetivo

O objetivo principal é executar um conjunto de microserviços (Online Boutique) em Kubernetes local usando Rancher Desktop, controlado por GitOps com ArgoCD, a partir de um repositório público no GitHub.

## Ferramentas Utilizadas

* **GitHub:** Atua como a "fonte da verdade". Armazena os arquivos de manifesto do Kubernetes que descrevem o estado desejado da nossa aplicação.
* **Rancher Desktop:** Uma aplicação de desktop que configura e gerencia um ambiente Kubernetes local de forma simplificada.
* **Kubernetes:** A plataforma de orquestração de contêineres que executa, escala e gerencia a aplicação de forma automatizada e resiliente.
* **ArgoCD:** A ferramenta de Continuous Delivery que implementa o fluxo GitOps. Ele "observa" o repositório Git e aplica qualquer alteração no cluster Kubernetes.
* **Online Boutique:** Uma aplicação de microsserviços de demonstração do Google, usada como carga de trabalho para este projeto.

## Pré-requisitos

As ferramentas a seguir são necessárias para a execução do projeto. Elas compõem o ambiente local de desenvolvimento e interação com o cluster.

-   [ ] Rancher Desktop instalado com o Kubernetes habilitado.
-   [ ] `kubectl` configurado e funcionando.
-   [ ] Git instalado localmente.
-   [ ] Docker funcionando localmente.
-   [ ] Uma conta no GitHub com um repositório público criado.

## Passo a Passo da Implementação

### Etapa 1: Preparação do Repositório Git

O primeiro passo é preparar o repositório que servirá como a fonte da verdade para o ArgoCD.

1.  **Fork do Repositório Original:** É necessário fazer um fork do repositório `https://github.com/GoogleCloudPlatform/microservices-demo`. Isso cria uma cópia pessoal do projeto sob sua conta do GitHub, permitindo que você tenha controle total sobre o código-fonte.
2.  **Criação do Repositório GitOps:** Crie um novo repositório público no GitHub (ex: `gitops-microservices`). Este repositório será dedicado a armazenar apenas os manifestos de implantação, servindo como uma fonte de verdade limpa e focada para o estado da infraestrutura.
3.  **Estruturação dos Manifestos:** O objetivo é isolar apenas o arquivo de manifesto do Kubernetes. Clone o repositório forkado, copie o arquivo `release/kubernetes-manifests.yaml` e adicione-o ao seu novo repositório GitOps seguindo a estrutura recomendada:
    ```
    gitops-microservices/
    └── k8s/
        └── online-boutique.yaml
    ```
    Esta estrutura organizada (`gitops-microservices/k8s/online-boutique.yaml`) facilita a referência aos manifestos pelo ArgoCD.

### Etapa 2: Instalação do ArgoCD

Com o repositório pronto, instalamos o ArgoCD no cluster Kubernetes para que ele possa começar a gerenciar o ambiente.

1.  **Criar o Namespace:**
    ```bash
    kubectl create namespace argocd
    ```
    Este comando cria um "namespace" (um espaço de trabalho virtual e isolado) dentro do Kubernetes, dedicado a conter todos os recursos do ArgoCD, mantendo-o organizado e separado da nossa aplicação.

2.  **Aplicar o Manifesto de Instalação:**
    ```bash
    kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
    ```
    O comando `kubectl apply -f` instrui o Kubernetes a ler um arquivo de manifesto (neste caso, diretamente da URL oficial do ArgoCD) e criar todos os recursos (Deployments, Services, ConfigMaps, etc.) definidos nele. A flag `-n argocd` garante que tudo seja criado dentro do namespace do ArgoCD.

### Etapa 3: Configuração da Aplicação no ArgoCD

Agora, conectamos o ArgoCD ao nosso repositório Git, criando um recurso chamado "Application".

1.  **Acessar o ArgoCD:** Para interagir com o ArgoCD, precisamos expor sua interface (que roda dentro do cluster) e obter a senha de administrador.
    * **Port-Forward:** O comando `kubectl port-forward svc/argocd-server -n argocd 8080:443` cria um túnel de rede seguro da sua máquina local (na porta 8080) para o serviço da API do ArgoCD dentro do cluster, tornando a interface acessível em `https://localhost:8080`.
    * **Obter Senha:** A senha inicial é armazenada em um "Secret" do Kubernetes. O comando `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d` extrai essa senha, que está codificada em Base64, e a decodifica para formato legível.

2.  **Criar a Aplicação via CLI:** Foi usado o CLI do ArgoCD para criar a aplicação de forma declarativa.
    ```bash
    # Autentica o CLI com o servidor do ArgoCD
    argocd login localhost:8080 --insecure

    # Cria o recurso "Application"
    argocd app create online-boutique \
    --repo [https://github.com/SEU_USUARIO_GITHUB/gitops-microservices.git](https://github.com/SEU_USUARIO_GITHUB/gitops-microservices.git) \
    --path k8s \
    --dest-server [https://kubernetes.default.svc](https://kubernetes.default.svc) \
    --dest-namespace default \
    --sync-policy automated
    ```
    * `argocd app create online-boutique`: Define o nome do nosso aplicativo no ArgoCD.
    * `--repo ...`: Especifica o URL do nosso repositório Git, a fonte da verdade.
    * `--path k8s`: Indica ao ArgoCD para procurar os manifestos na pasta `k8s/` dentro do repositório.
    * `--dest-server https://kubernetes.default.svc`: Aponta para a API do cluster Kubernetes de destino. `kubernetes.default.svc` é o endereço DNS interno do próprio cluster onde o ArgoCD está rodando.
    * `--dest-namespace default`: Define que os recursos da aplicação devem ser implantados no namespace `default`.
    * `--sync-policy automated`: Configura o ArgoCD para monitorar o repositório e aplicar automaticamente quaisquer novas mudanças no cluster, que é o coração do processo GitOps.

### Etapa 4: Verificação e Acesso à Aplicação

Com a aplicação sincronizada, verificamos se os microsserviços estão rodando e acessamos a loja.

1.  **Verificar os Pods:**
    ```bash
    kubectl get pods -n default
    ```
    Este comando lista todos os pods no namespace `default`. É esperado ver vários pods (frontend, cartservice, etc.) sendo criados e, eventualmente, atingindo o status `Running`, o que confirma que o deploy foi bem-sucedido.

2.  **Acessar o Frontend:**
    ```bash
    kubectl port-forward svc/frontend-external 8081:80
    ```
    Como o serviço do frontend é do tipo `ClusterIP` por padrão, ele só é acessível de dentro do cluster. Este comando cria um novo túnel da sua máquina local (porta 8081) para a porta do serviço `frontend-external` dentro do cluster, permitindo o acesso via navegador.

3.  Abra o navegador e acesse `http://localhost:8081` para ver a loja online.
