# ansible
playbook ansible

## Playbooks

- `apache.yml`: instala o Apache e publica a pasta `site/` nos hosts do grupo `webserver`.
- `haproxy.yml`: instala o HAProxy e aplica o `haproxy.cfg` nos hosts do grupo `balancer`.

## Antes de executar

Ajuste o `inventario.ini` com os IPs do seu ambiente:

- `[balancer]`: servidor que vai receber o HAProxy.
- `[webserver]`: servidores que vão receber o Apache.

Os IPs do grupo `webserver` também aparecem nas linhas `server` do `haproxy.cfg`. Se mudar no inventário, mude lá também.

## Como executar

• Para executar a playbook segue o exemplo abaixo:

```bash
ansible-playbook -i inventario.ini -u root --private-key ~/.ssh/id_rsa apache.yml
```

• Para configurar o balanceador:

```bash
ansible-playbook -i inventario.ini -u root --private-key ~/.ssh/id_rsa haproxy.yml
```
