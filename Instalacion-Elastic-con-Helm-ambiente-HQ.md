kubectl create namespace elastic
helm repo add elastic https://helm.elastic.co
helm repo update

helm install elasticsearch elastic/elasticsearch -f valuesElastic.yaml -n elastic
helm install kibana elastic/kibana -f valuesKibana.yaml -n elastic 


En los values de kibana completar los campos del FQDN
ingress:
  annotations:
    traefik.ingress.kubernetes.io/router.tls.domains.0.main: 
  hosts: