# Stack Prometheus/Grafana:
Hardware do Host: CPU, Memória, Disco e Load Average via Node Exporter.
Disponibilidade de Serviços: Status UP/DOWN dos targets configurados.
Alertas: Envio de e-mails via Alertmanager com templates HTML customizados.


1. *Adicionar o Prometheus* como Fonte de Dados (Data Source)
  Como o Grafana está dentro do Docker, ele não acessa o Prometheus via localhost. 
  Ele usa o nome do container definido no seu arquivo compose.

  Na seção HTTP, campo Prometheus server URL, digite exatamente:

  http://prometheus:9090

  Role até o final da página e clique em Save & test.

  Você deve ver uma mensagem verde dizendo: "Successfully queried the Prometheus API".


2. (Opcional) Importe um Dashboard Pronto
# Se quiser economizar tempo, pode importar dashboards prontos da comunidade:
# https://grafana.com/grafana/dashboards/
http://localhost:3000/dashboard/import
Digite o ID: 1860 (Node Exporter Full)
Clique em Load
Selecione o data source Prometheus
Clique em Import

#Dashboards prontos no Grafana 
14282 - Cadvisor exporter
7587 - Prometheus Blackbox Exporter
6742 - PostgreSQL Statistics
12079 - MongoDB
9336 - Prometheus MSSQL Exporter

### Modelo de alertmanager.yml (está na sessão .gitignore)

global:
  resolve_timeout: 5m
  # Configurações globais de SMTP (exemplo Gmail)
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'seu-email@gmail.com'
  smtp_auth_username: 'seu-email@gmail.com'
  # ATENÇÃO: Aqui vai a "Senha de App", não sua senha de login normal
  smtp_auth_password: 'xxxx xxxx xxxx xxxx' 
  smtp_require_tls: true

route:
  group_by: ['alertname', 'severity']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'email-receiver' # Define o receiver padrão

  routes:
    # Exemplo: Se for crítico, enviar para o mesmo e-mail (ou outro)
    - match:
        severity: critical
       receiver: 'email-receiver'

receivers:
  - name: 'email-receiver'
    email_configs:
      - to: 'destinatario@empresa.com'
        send_resolved: true # Avisa quando o problema for resolvido
        headers:
          Subject: 'Alerta Prometheus: {{ .GroupLabels.alertname }}'
        # Opcional: HTML personalizado para o corpo do e-mail
        html: '{{ template "email.default.html" . }}'



# REALIZAR  testes de Stress
sudo apt-get update && sudo apt-get install stress -y

# TESTE DE STRESS Alerta: CPU Crítica
stress --cpu $(nproc) --timeout 240

# Alerta: Memória Alta - alert: HighMemoryUsage
docker run --rm -it polinux/stress stress --vm 1 --vm-bytes 14000M --timeout 60s

# Alerta: Memória Crítica - alert: CriticalMemoryUsage
docker run --rm -it polinux/stress stress --vm 1 --vm-bytes 14000M --timeout 60s

# Alerta: Serviço Fora do Ar - alert: ServiceDown
# Alerta: Node Exporter Inacessível - alert: NodeExporterDown
1. parar um target e retornar o serviço
  docker stop node_exporter

  docker start node_exporter


# Comandos úteis (debug rápido)
# Execute os comandos abaixo para checar status e logs:
1. Ver regras carregadas no Prometheus: http://localhost:9090/rules
2. Ver alerts disparados: http://localhost:9090/alerts
3. Ver status do Alertmanager: http://localhost:9093/#/status
4. Logs do Alertmanager: docker-compose logs -f alertmanager
5. Checklist de debugging (prático — marque e teste)
[. ] Verifique se docker-compose up --build -d subiu os serviços sem erros.
    docker ps deve mostrar prometheus, alertmanager, grafana.
[. ] Em Prometheus UI (/rules) confirme que alert_rules.yml aparece e a regra está ativa.
    Se não aparecer: ajuste rule_files no prometheus.yml e reinicie Prometheus.
[. ] Em Prometheus UI (/alerts) confirme que o alerta entrou em firing durante o teste de stress.
[. ] Se o alerta aparece como firing, confirme que o Alertmanager recebeu: ver /alerts no Alertmanager UI.
[. ] Cheque docker-compose logs alertmanager por erros como smtp auth failed, dial tcp ou unauthorized.
[. ] Verifique alertmanager.yml gerado (após startup, dentro do container):
    docker exec -it alertmanager cat /etc/alertmanager/alertmanager.yml
    Confirme valores substituídos e que smtp_auth_password não está vazio.
[. ] Se usar Gmail: confirme Senha de App criada e usada em SMTP_PASSWORD.
[. ] Se não quiser expor senha no YAML, utilize variant smtp_auth_password_file 
    (montando um arquivo com permissão restrita) ou Docker secrets (mais seguro em produção).
[. ] Teste SMTP diretamente com swaks ou openssl s_client para validar autenticação e TLS.
[. ] Se tudo ok e ainda sem e-mail: confirme spam, filtros, rate-limits do provedor.
6. Verifique Logs para Diagnosticar
        Antes de aplicar soluções, descubra por que os containers param:
        Verifique logs dos containers que pararam
docker-compose logs --tail=50 prometheus
docker-compose logs --tail=50 node_exporter
docker-compose logs --tail=50 grafana

7. Verifique se há containers "dead"
  docker-compose ps -a

#Configuração cAdvisor (para ver o consumo individual de cada container) 
#Configuração Blackbox Exporter (para testar se seus sites/APIs estão respondendo HTTP 200) no seu docker-compose.yml

8. Monitorando o PostgreSQL
# obter o IP externo do banco 
comando: docker exec <nome-do-container> hostname -I

# Crie a rede bridge compartilhada manualmente
docker network create bigdata-net

9. Solução Recomendada (Limpeza do Docker)
  docker-compose down --remove-orphans
