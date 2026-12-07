# TaskFlow

[![CI](https://github.com/FellypePires/taskflow/actions/workflows/ci.yml/badge.svg)](https://github.com/FellypePires/taskflow/actions/workflows/ci.yml)

API REST de tarefas em Python (FastAPI). Projeto-base da disciplina **DevOps Tools** (ADS · UNIPAR · 2026).

> Este repositório começa **sem nenhuma automação**. A cada semana, sua dupla adiciona uma camada DevOps:
> versionamento → colaboração → CI → containers e deploy → infraestrutura como código → monitoramento.

## Endpoints

| Método | Rota | O que faz |
| --- | --- | --- |
| GET | `/tasks` | Lista todas as tarefas |
| GET | `/tasks/{id}` | Busca uma tarefa pelo id; retorna 404 se não existir |
| GET | `/tasks?done=true` ou `?done=false` | Filtra tarefas por status; sem parâmetro, lista todas |
| POST | `/tasks` | Cria uma tarefa (`{"title": "...", "done": false}`) |
| PUT | `/tasks/{id}` | Atualiza uma tarefa |
| DELETE | `/tasks/{id}` | Remove uma tarefa |

Os dados ficam em memória: reiniciou a API, as tarefas somem.

## Como rodar

Requisito: Python 3.12 ou mais recente.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Abra <http://127.0.0.1:8000/docs> para testar os endpoints pelo navegador.

## Como rodar com Docker

```bash
docker build -t taskflow .
docker run -d -p 8000:8000 taskflow
```

Acesse <http://localhost:8000/docs>

A imagem usa build multi-stage, base `python:3.12-slim` e roda como o usuário sem privilégio
`appuser` (`docker exec <container> whoami` mostra `appuser`).

Imagem publicada a cada versão:
`ghcr.io/fellypepires/taskflow:v0.4`

## Como testar

```bash
pytest
```

## Estrutura

```
app/main.py                   # a API
tests/                        # 9 testes automatizados (pytest)
requirements.txt              # dependências com versões fixas
Dockerfile, .dockerignore     # imagem de container multi-stage
.github/workflows/ci.yml      # CI: lint e testes em push e PR
.github/workflows/cd.yml      # CD: publica a imagem no ghcr.io a cada tag v*
k8s/                          # Deployment e Service do Kubernetes
docs/                         # situações-problema (PBL), conflito e prints
```

---

## Checkpoint 1 (tag `v0.1`): o que sua dupla deve fazer

- [x] Fazer **fork** deste repositório e adicionar o colega como *collaborator* (trabalho individual, sem collaborator)
- [x] Criar um `.gitignore` para Python (inclua `.venv/` e `__pycache__/`)
- [x] Fazer **pelo menos 5 commits** no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/), dos dois integrantes (trabalho individual)
- [x] Substituir a seção "Integrantes" abaixo e completar este README
- [x] Adicionar o print do `git log --graph --oneline` do laboratório
- [x] Criar `docs/pbl-semana1.md` com a situação-problema EntregaJá
- [x] Criar a tag: `git tag v0.1` e `git push --tags`

### `git log --graph --oneline` (até a tag `v0.1`)

```text
$ git log --graph --oneline v0.1
* e98c2ee docs(readme): marca itens concluídos do checkpoint 1
* 13810e9 chore: adiciona .gitignore para Python
* b518579 docs(readme): preenche integrantes com @FellypePires
* dde740b docs(pbl): define autor único na análise da semana 1
* 1e6717e docs: adiciona análise PBL da semana 1 (situação EntregaJá)
* ff36291 chore: versão inicial do projeto-base TaskFlow
* 7be3055 Initial commit
```

## Checkpoint 2 (tag `v0.2`)

- `GET /tasks/{id}` retorna a tarefa ou HTTP 404.
- `GET /tasks?done=true|false` filtra por status; sem parâmetro, lista tudo.
- Os testes das duas funcionalidades ficam em arquivos separados em `tests/`.
- `.github/pull_request_template.md` padroniza a descrição dos PRs.
- `docs/pbl-semana2.md` e `docs/conflito.md` registram as atividades da Aula 02.

## Pull Requests

| PR | Conteúdo |
| --- | --- |
| [#1](https://github.com/FellypePires/taskflow/pull/1) | Checkpoints 2 e 3: busca por id, filtro por status, testes, CI e documentação |
| [#2](https://github.com/FellypePires/taskflow/pull/2) | Checkpoint 4: Dockerfile multi-stage, `.dockerignore` e "Como rodar com Docker" |
| [#3](https://github.com/FellypePires/taskflow/pull/3) | Checkpoint 4: workflow de CD que publica a imagem no ghcr.io a cada tag |
| [#4](https://github.com/FellypePires/taskflow/pull/4) | Checkpoint 4: Deployment e Service do Kubernetes |
| [#5](https://github.com/FellypePires/taskflow/pull/5) | Demonstração do Checkpoint 3: CI bloqueando o merge (fechado sem merge) |
| [#6](https://github.com/FellypePires/taskflow/pull/6) | Checkpoint 4: documentação (Kubernetes, ShopRápido) e prints do CI e do cluster |

## Integração contínua (Checkpoint 3)

Todo push e todo PR para a `main` rodam o workflow `.github/workflows/ci.yml`: lint com Ruff e
testes com cobertura mínima de 70%. A regra de proteção da `main` exige Pull Request e o check
`testes` verde.

### PR bloqueado por teste quebrado

No [PR #5](https://github.com/FellypePires/taskflow/pull/5) o teste de título vazio foi alterado
de propósito para esperar 201 em vez de 422. O check `testes` (marcado como *Required*) falhou e
o merge ficou bloqueado; o log mostra `FAILED tests/test_validacao.py::test_post_titulo_vazio_retorna_422`
com `assert 422 == 201`.

![PR bloqueado](docs/img/ci-bloqueado.png)

![Log do erro](docs/img/ci-log.png)

### Depois da correção

O valor voltou para 422 no mesmo PR, a CI rodou de novo e ficou verde (commit ✗ seguido de ✓).
O PR foi fechado sem merge: serviu só como prova de que a proteção funciona.

![CI verde](docs/img/ci-verde.png)

### GitHub Actions e Jenkins

| Aspecto | GitHub Actions | Jenkins |
| --- | --- | --- |
| Configuração inicial | Workflow YAML no repositório; normalmente poucos passos para um projeto hospedado no GitHub. | Requer uma instância/agent acessível, instalação e configuração inicial de plugins e credenciais. |
| Leitura | YAML próximo do código e versionado junto com ele. | Pipeline pode ser declarativo em `Jenkinsfile`; interface e plugins também influenciam a experiência. |
| Onde executa | Runners hospedados pelo GitHub ou runners próprios. | Controller e agents administrados pela equipe, localmente ou em infraestrutura escolhida. |
| Manutenção | GitHub mantém o serviço hospedado; o projeto mantém workflow, actions e runners próprios. | A equipe mantém servidor, atualizações, plugins, credenciais, disponibilidade e agentes. |

## Entrega contínua (Checkpoint 4)

O workflow `.github/workflows/cd.yml` roda quando uma tag `v*` é enviada: faz login no
GitHub Container Registry com o `GITHUB_TOKEN`, constrói a imagem com o `Dockerfile` e publica
`ghcr.io/fellypepires/taskflow:<tag>`. A CI roda a cada PR; o CD roda a cada versão marcada,
e a tag só é criada com a `main` verde.

## Kubernetes

Manifestos em `k8s/`: Deployment com 3 réplicas, rolling update sem indisponibilidade
(`maxSurge: 1`, `maxUnavailable: 0`) e readinessProbe em `/tasks`, e Service NodePort
(porta 30080).

```bash
kubectl apply -f k8s/
kubectl get pods
```

### 3 Pods rodando

![Pods](docs/img/k8s-pods.png)

### Rollback de uma versão quebrada

![Rollback](docs/img/k8s-rollback.png)

A imagem foi trocada por uma tag que não existe (`v9.9`): o Pod novo ficou em `ErrImagePull`
e nunca passou na readinessProbe, então os 3 Pods antigos seguiram atendendo e a API não saiu
do ar (`maxUnavailable: 0`). O `kubectl rollout undo` voltou o Deployment para a revisão anterior.

## Integrantes

- Fellype Pires (@FellypePires)
