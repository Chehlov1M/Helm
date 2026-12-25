# Домашнее задание к занятию «Helm»

Установка и обновление приложений в Kubernetes с помощью Helm.

## Цель задания

В тестовой среде Kubernetes установить и обновить приложения с помощью Helm: упаковать приложение в Helm-чарт с настройкой версий образов через переменные и развернуть несколько копий приложения в разных неймспейсах.

## Чеклист готовности

- Установленное k8s-решение: MicroK8S (v1.28+).
- Установленный локальный kubectl.
- Установленный локальный Helm (v3).
- Редактор YAML-файлов с подключенным репозиторием GitHub.

Проверка окружения:

```bash
kubectl version --client
helm version
microk8s status
```

## Структура репозитория

```
helm-hw/
├── README.md
└── charts/
    └── myapp/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── deployment.yaml
            ├── service.yaml
            └── statefulset.yaml
```

## Задание 1. Подготовить Helm-чарт для приложения

Приложение упаковано в чарт `charts/myapp`. Каждый компонент приложения деплоится отдельным deployment'ом или statefulset'ом — за это отвечает поле `kind` в переменных компонента. Версия образа задаётся переменной (`tag`), поэтому её можно менять при установке и обновлении релиза.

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

По каждому включённому компоненту рендерится свой контроллер (Deployment или StatefulSet — в зависимости от значения `kind`):

```yaml
{{- range $name, $c := .Values.components }}
{{- if $c.enabled }}
---
apiVersion: apps/v1
kind: {{ $c.kind }}
metadata:
  name: {{ $.Chart.Name }}-{{ $name }}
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
  serviceName: {{ $.Chart.Name }}-{{ $name }}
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
  name: {{ $.Chart.Name }}-{{ $name }}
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

Линт и рендер шаблонов без установки в кластер:

```bash
helm lint charts/myapp
helm template myapp charts/myapp
```

<!-- СКРИНШОТ: вывод helm lint и helm template -->

## Задание 2. Запустить две версии в разных неймспейсах

Три релиза из условия задания: первую версию — в namespace `app1`, вторую версию — в том же неймспейсе, третью — в `app2`.

### Установка релизов

```bash
helm install app1-v1 charts/myapp -n app1 --create-namespace \
  --set components.frontend.tag=1.25 --set components.backend.tag=1.24

helm install app1-v2 charts/myapp -n app1 \
  --set components.frontend.tag=1.26 --set components.backend.tag=1.26

helm install app2-v1 charts/myapp -n app2 --create-namespace \
  --set components.frontend.tag=1.27 --set components.backend.tag=1.25
```

### Список релизов

```bash
helm list -A
```

<!-- СКРИНШОТ: вывод helm list -A — три релиза в двух неймспейсах -->

### Поды в обоих неймспейсах

```bash
kubectl get pods -n app1 -o wide
kubectl get pods -n app2
```

<!-- СКРИНШОТ: вывод kubectl get pods -n app1 и -n app2 -->

### Контроллеры и сервисы

```bash
kubectl get deploy,sts,svc -n app1
kubectl get deploy,sts,svc -n app2
```

<!-- СКРИНШОТ: вывод kubectl get deploy,sts,svc -->

### Проверка версий образов

Каждый релиз работает со своей версией образа:

```bash
kubectl get pods -n app1 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
kubectl get pods -n app2 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
```

Ожидаемый результат: поды релиза `app1-v1` работают с образами `nginx:1.25` и `nginx:1.24`, релиза `app1-v2` — с `nginx:1.26`, релиза `app2-v1` — с `nginx:1.27` и `nginx:1.25`.

<!-- СКРИНШОТ: вывод с образами — видно, что версии в релизах разные -->

## Обновление релиза

Версия образа меняется через переменную чарта — обновление выполняется через `helm upgrade`:

```bash
helm upgrade app1-v1 charts/myapp -n app1 \
  --set components.frontend.tag=1.27

kubectl rollout status deployment/myapp-frontend -n app1
```

<!-- СКРИНШОТ: helm upgrade и обновлённый вывод kubectl get pods -n app1 -->

## Удаление релизов

```bash
helm uninstall app1-v1 app1-v2 -n app1
helm uninstall app2-v1 -n app2
kubectl delete ns app1 app2
```

## Выводы

- Helm-чарт позволяет деплоить одно и то же приложение в разные окружения с разными параметрами: неймспейс, версия образа, количество реплик задаются переменными.
- Версия образа задаётся в `values.yaml` и переопределяется через `--set` при установке и обновлении — пересобирать чарт не нужно.
- Несколько релизов одного чарта спокойно живут в одном кластере: в `app1` работают две версии приложения, в `app2` — третья.
- Линт (`helm lint`) и рендер (`helm template`) позволяют проверить чарт до установки в кластер.
