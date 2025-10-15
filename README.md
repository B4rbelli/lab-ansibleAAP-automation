# Lab Ansible Automation – Deploy de Zabbix e Grafana

Este laboratório demonstra o uso do **Ansible** para automatizar o provisionamento e configuração de ambientes de monitoramento baseados em **Zabbix** e **Grafana** em servidores Linux (Ubuntu Server).

## Objetivos
- Automatizar instalação e configuração de servidores.
- Padronizar ambientes em múltiplas instâncias.
- Aplicar **Infraestrutura como Código (IaC)** com Ansible.

## Estrutura
- `inventory/hosts.ini` – inventário de hosts (ajuste IPs e chaves).
- `playbooks/setup_linux.yml` – configuração base do servidor.
- `playbooks/install_zabbix.yml` – instalação e configuração do Zabbix (PostgreSQL).
- `playbooks/install_grafana.yml` – instalação do Grafana.

## Pré‑requisitos
- Control node com Ansible 2.12+
- Acesso SSH aos servidores (Ubuntu 22.04+)
- Python3 e `python3-psycopg2` nos servidores (o playbook `setup_linux.yml` instala).

## Execução
```bash
ansible-playbook -i inventory/hosts.ini playbooks/setup_linux.yml
ansible-playbook -i inventory/hosts.ini playbooks/install_zabbix.yml
ansible-playbook -i inventory/hosts.ini playbooks/install_grafana.yml
```

## Notas
- Altere senhas/variáveis de banco no `install_zabbix.yml` conforme sua política.
- Para ambiente AWS, utilize usuários `ubuntu` e chaves `.pem` no inventário.
- Após a execução:
  - Zabbix Frontend via Apache: `http://<IP_ZABBIX>/zabbix`
  - Grafana: `http://<IP_GRAFANA>:3000` (admin / admin)

## Autor
**Samuel Barbelli** – https://linkedin.com/in/samuelbarbelli
