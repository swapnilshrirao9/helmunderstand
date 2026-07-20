helm create myfirst-helmchart
helm install release-name myfirst-helmchart

helm repo -h
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm show values ingress-nginx/ingress-nginx

helm history release-name

helm rollback release-name 1

Functions

	if we want to execute in changes in tempalet/deploy.yaml
	like 
	Hello > HELLO
	name: {{ .Values.deployment.name | upper }}
	or 
	Hello > "HELLO"
	name: {{ .Values.deployment.name | upper | qoute }}

	if we want some defualt name take
       so we can used 
	name: {{ defualt "myfrist-function" .Values.deployment.name }}
       if in case we want some message print in required to fill some value
        name: {{ required "This required values in name filed" .Values.deployment.name  }}

IF-Else Statement template/deployment.yaml
      
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: webapp
  name: webapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: webapp
    spec:
      containers:
      {{- if eq .Values.environment "prod"}}
      - image: webapp:prod
      {{- else if eq .Values.environment "dev" }}
      - image: webapp:dev
      {{- else }}
      - image: webapp:demo
      {{- end }}
        name: webapp
        resources: {}
status: {}

Second option Service
{{- if .Values.serviceaccount.create }}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-service-account
  namespace: default
{{- end }}
