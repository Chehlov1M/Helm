# Домашнее задание: Helm

Установка и обновление приложения в Kubernetes с помощью Helm.

## Задание 1. Подготовить Helm-чарт

Каждый компонент приложения деплоится отдельным контроллером: `frontend` — Deployment, `backend` — StatefulSet (в шаблоне вид контроллера выбирается по значению `kind` из values). Версия образа задаётся переменной `tag` в values.yaml или через `--set` при установке.

### Chart.yaml

```yaml
apiVersion: v2
name: myapp
description: Simple multi-component app for Helm homework
type: application
version: 0.1.0
appVersion: "1.0.0"
```

### values.yaml

```yaml
components:
  frontend:
    enabled: true
    kind: Deployment
    replicas: 1
    image: nginx
    tag: "1.25"

  backend:
    enabled: true
    kind: StatefulSet
    replicas: 1
    image: nginx
    tag: "1.24"

service:
  type: ClusterIP
  port: 80
```

### templates/deployment.yaml

```yaml
{{- range $name, $c := .Values.components }}
{{- if $c.enabled }}
---
apiVersion: apps/v1
kind: {{ $c.kind }}
metadata:
  name: {{ $.Release.Name }}-{{ $name }}
  labels:
    app: {{ $.Chart.Name }}
    component: {{ $name }}
spec:
  replicas: {{ $c.replicas }}
  selector:
    matchLabels:
      app: {{ $.Chart.Name }}
      component: {{ $name }}
  {{- if eq $c.kind "StatefulSet" }}
  serviceName: {{ $.Release.Name }}-{{ $name }}
  {{- end }}
  template:
    metadata:
      labels:
        app: {{ $.Chart.Name }}
        component: {{ $name }}
    spec:
      containers:
        - name: {{ $name }}
          image: "{{ $c.image }}:{{ $c.tag }}"
          ports:
            - containerPort: 80
{{- end }}
{{- end }}
```

### templates/service.yaml

```yaml
{{- range $name, $c := .Values.components }}
{{- if $c.enabled }}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ $.Release.Name }}-{{ $name }}
  labels:
    app: {{ $.Chart.Name }}
    component: {{ $name }}
spec:
  type: {{ $.Values.service.type }}
  selector:
    app: {{ $.Chart.Name }}
    component: {{ $name }}
  ports:
    - port: {{ $.Values.service.port }}
      targetPort: 80
{{- end }}
{{- end }}
```

### Проверка чарта

```bash
helm lint charts/myapp
helm template myapp charts/myapp
```

**Скриншот 1 — проверка чарта (helm lint + helm template).**

![Проверка чарта](01_lint_template.png)

*Что на скриншоте:* вывод `helm lint` (`1 chart(s) linted, 0 chart(s) failed`) и фрагмент вывода `helm template` с отрендеренными манифестами — Deployment, StatefulSet и два Service.

*Что доказывает:* чарт синтаксически валиден и шаблоны корректно рендерятся в готовые манифесты для всех компонентов.

## Задание 2. Две версии в разных неймспейсах

Устанавливаем три релиза одного чарта. Версии образов задаются через `--set`:

```bash
# первый релиз в app1
helm install app1-v1 charts/myapp -n app1 --create-namespace \
  --set components.frontend.tag=1.25 --set components.backend.tag=1.24

# второй релиз в том же неймспейсе app1 (другая версия образов)
helm install app1-v2 charts/myapp -n app1 \
  --set components.frontend.tag=1.26 --set components.backend.tag=1.26

# третий релиз в app2
helm install app2-v1 charts/myapp -n app2 --create-namespace \
  --set components.frontend.tag=1.27 --set components.backend.tag=1.25
```

**Скриншот 2 — установка релизов.**

![Установка релизов](02_install.png)

*Что на скриншоте:* вывод трёх команд `helm install` — у каждого релиза `STATUS: deployed`, `REVISION: 1`, указан неймспейс (app1, app1, app2).

*Что доказывает:* один и тот же чарт разворачивается в разные окружения с разными версиями образов.

```bash
helm list -A
```

**Скриншот 3 — список релизов.**

![Список релизов](03_helm_list.png)

*Что на скриншоте:* таблица `helm list -A` с тремя релизами `myapp-0.1.0` — `app1-v1` и `app1-v2` в неймспейсе app1, `app2-v1` в неймспейсе app2. (Строка traefik — системный аддон MicroK8S, к заданию не относится.)

*Что доказывает:* все три релиза установлены и находятся в статусе deployed.

```bash
kubectl get pods -n app1 -o wide
kubectl get pods -n app2 -o wide
```

**Скриншот 4 — поды в неймспейсах.**

![Поды](04_pods.png)

*Что на скриншоте:* в app1 — 4 пода (`app1-v1-backend`, `app1-v1-frontend`, `app1-v2-backend`, `app1-v2-frontend`), в app2 — 2 пода; все в статусе `Running` 1/1.

*Что доказывает:* два релиза в одном неймспейсе и один в другом работают одновременно, не конфликтуя по именам ресурсов (имена объектов включают имя релиза).

```bash
kubectl get deploy,sts,svc -n app1
kubectl get deploy,sts,svc -n app2
```

**Скриншот 5 — контроллеры и сервисы.**

![Контроллеры и сервисы](05_workloads.png)

*Что на скриншоте:* в каждом неймспейсе — по одному Deployment и StatefulSet на релиз и по два Service (frontend, backend).

*Что доказывает:* компоненты приложения деплоятся отдельными Deployment/StatefulSet, как требует задание, и к каждому подключён свой Service.

### Проверка версий образов

```bash
kubectl get pods -n app1 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
kubectl get pods -n app2 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
```

**Скриншот 6 — версии образов по подам.**

![Версии образов](06_images.png)

*Что на скриншоте:* вывод jsonpath с образами подов: `app1-v1-*` — nginx:1.24 и nginx:1.25, `app1-v2-*` — nginx:1.26, `app2-v1-*` — nginx:1.25 и nginx:1.27.

*Что доказывает:* версии приложения задаются переменными чарта и различаются между релизами — главная проверка цели задания.

### Обновление релиза через Helm

```bash
helm upgrade app1-v1 charts/myapp -n app1 --set components.frontend.tag=1.27

kubectl rollout status deployment/app1-v1-frontend -n app1
kubectl get pods -n app1 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
```

**Скриншот 7 — обновление версии через helm upgrade.**

![Обновление релиза](07_upgrade.png)

*Что на скриншоте:* вывод `helm upgrade` с `REVISION: 2`, успешный `kubectl rollout status` и финальный список образов, где у `app1-v1-frontend` образ изменился с nginx:1.25 на nginx:1.27.

*Что доказывает:* версия приложения обновляется через Helm без ручного редактирования манифестов.

## Вывод

В ходе работы приложение упаковано в Helm-чарт: компоненты вынесены в отдельные Deployment и StatefulSet, версия образа задаётся переменной. Один чарт развёрнут тремя релизами в двух неймспейсах (две версии в app1, третья в app2), после чего одна из версий обновлена командой `helm upgrade`. Helm позволяет переиспользовать один набор шаблонов для любого количества окружений и версий, параметризуя их через values.
