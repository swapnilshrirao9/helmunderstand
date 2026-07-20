#helm install 
helm install myrelease ./my-frist-chart   --kube-insecure-skip-tls-verify

helm list
helm uninstall myrealease

function 
	#Default function
	 name: {{ default "my-frist" .Values.name }}-configmap	


	apiVersion: v1
	kind: ConfigMap
	metadata:
	#  Required
	  name: {{ required "Configmap name is required" .Values.name }}-configmap
	data:
 	 myvalue: "Hello World"
	  drink: {{ .Values.drink | upper | quote }}
	  food: {{ .Values.food | title | quote }}	
           
#If Else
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

Service - file 
environment: dev
serviceaccount:
  create: false

# With 
{{- with .Values.deployment }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .name }}
spec:
  replicas: {{ .replica }}
  selector:
    matchLabels:
      app: {{ .name }}
  template:
    metadata:
      labels:
        app: {{ .name }}
    spec:
      containers:
      {{- with .image }}
      - image: {{ .repository }}:{{ .tag }}
      {{- end }}
        name:  {{ $.Values.container.name }}
      {{- with .ports }}
        ports:
        - containerPort: {{ .port1 }}
        - containerPort: {{ .port2 }}
      {{- end }}
{{- end }}

#Values.yaml 
container:
  name: webapp-container
deployment:
  name: webapp-deployment
  replica: 2
  image: 
    repository: nginx
    tag: 1.19
  ports:
    port1: 80
    port2: 8080

# Range Binding
{{- range .Values.users }}
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: {{ .name }}-role-binding
subjects:
  - kind: User
    name: {{ .name }}
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: {{ .role }}
  apiGroup: rbac.authorization.k8s.io
{{- end }}
#Value.yaml
users:
  - name: Alice
    role: admin
  - name: Bob
    role: editor
  - name: Charlie
    role: viewer

users:
 - Alice
 - Bob
 - Charlie


# Named Template (_helper.tpl)
_helper.tpl #file
{{- define "labels" }}
    app: nginx
    env: dev
{{- end }}

deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    {{- template "labels" }}
spec:
  replicas: 1
  selector:
    matchLabels:
      {{- include "labels" . | indent 2 }}
  template:
    metadata:
      labels:
        {{- include "labels" . | indent 4 }}
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80

