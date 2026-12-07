# Situação-problema: ShopRápido

> **Disciplina:** DevOps Tools (ADS · UNIPAR · 2026)
> **Projeto:** TaskFlow, Checkpoint 4 (`v0.4`)
> **Autor:** Fellype Pires (@FellypePires)

## Cenário

O e-commerce ShopRápido roda num único servidor. Cada deploy deixa o site 15 minutos fora do ar:
o técnico para a aplicação, atualiza os pacotes do Python, copia o código e reinicia. Na véspera
da Black Friday, uma correção no carrinho foi publicada às 20h; o servidor tinha uma versão de
biblioteca diferente da usada pelo dev, a aplicação não voltou e foram 2 horas para descobrir o
problema e reinstalar a versão antiga à mão.

## 1. Diagnóstico

| Problemas de ambiente | Problemas de deploy |
| --- | --- |
| A versão da biblioteca no servidor era diferente da usada pelo dev: o que foi testado não é o que rodou. | Todo deploy para a aplicação: são 15 minutos fora do ar a cada versão. |
| Os pacotes do Python são atualizados à mão no servidor, sem versão fixa nem registro. | Existe um único servidor: se a versão nova não sobe, não há outra cópia atendendo. |
| O ambiente de produção é montado manualmente e não pode ser reproduzido nem testado antes. | Não há rollback: voltar à versão anterior levou 2 horas de reinstalação manual. |
| Não há um artefato imutável e versionado que represente "a versão do carrinho". | Deploy de alto risco feito na véspera do pico de vendas, sem verificação de saúde antes de liberar tráfego. |

Os problemas de **ambiente** se resolvem empacotando a aplicação numa **imagem de container**
versionada (Python, bibliotecas e código juntos), gerada pela CI e publicada num registry. A
imagem testada é exatamente a que vai para produção.

## 2. Estratégia escolhida

**Rolling update no Kubernetes**, com `readinessProbe`, `maxSurge: 1` e `maxUnavailable: 0`.

Justificativa (indisponibilidade, usuários afetados e custo):

- **Indisponibilidade:** zero. O Kubernetes sobe um Pod novo, espera a `readinessProbe` responder
  e só então desliga um Pod antigo. Com `maxUnavailable: 0` nunca há menos réplicas do que o
  desejado.
- **Usuários afetados:** se a versão nova estiver quebrada (como na Black Friday), o Pod novo
  não fica pronto e **não recebe tráfego**; o rollout para e as réplicas antigas continuam
  atendendo. Com bug que passa na probe, só a fração de Pods já trocados é afetada até o rollback.
- **Custo:** baixo. Usa no máximo uma réplica extra durante a troca (`maxSurge: 1`), em vez de
  dobrar a infraestrutura como no blue-green.

Comparação com as outras opções no simulador:

- **Blue-green** troca e volta instantaneamente, mas exige manter dois ambientes completos;
  caro para uma loja que hoje tem um único servidor.
- **Canary** é a mais segura para mudanças grandes, mas precisa de roteamento por percentual
  e de métricas para decidir a promoção (monitoramento da Semana 6). É um bom próximo passo
  depois que a ShopRápido tiver observabilidade.

## 3. Rollback em menos de 1 minuto

Cada versão é uma imagem com tag fixa (`v0.4`, `v0.5`…), nunca `latest`, e o Deployment guarda o
histórico de revisões. Para voltar:

```bash
kubectl rollout undo deployment/taskflow      # volta para a revisão anterior
kubectl rollout status deployment/taskflow    # acompanha até concluir
```

O cluster já tem a imagem anterior em cache e as réplicas antigas ainda estão rodando quando o
problema aparece durante o rollout; a volta leva segundos, sem reinstalar nada à mão. Para
uma versão específica: `kubectl rollout undo deployment/taskflow --to-revision=N`.

## 4. Simulação

No Kubernetes Playground do Killercoda, o Deployment do TaskFlow foi aplicado com 3 réplicas.
Em seguida a imagem foi trocada por uma tag inexistente (`v9.9`): o Pod novo ficou em
`ErrImagePull`, os 3 Pods antigos continuaram `Running` e a API não saiu do ar. O
`kubectl rollout undo` devolveu o Deployment à revisão anterior.

![Rolling update e rollback](img/k8s-rollback.png)
