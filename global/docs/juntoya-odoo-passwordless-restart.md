# JuntoYa TEST — passwordless restart Odoo

**Зачем:** агент после rsync новых полей/Python часто не может сделать `-u` без рестарта воркеров; у `ekarasev` sudo с паролем → простой.

**Один раз** на VM (под `ekarasev`, введёт пароль sudo):

```bash
ssh -t juntoya-odoo 'sudo tee /etc/sudoers.d/ekarasev-odoo-restart >/dev/null <<EOF
# Allow agent/deploy to restart Odoo TEST without interactive password
ekarasev ALL=(root) NOPASSWD: /bin/systemctl restart odoo, /bin/systemctl restart odoo.service, /bin/systemctl status odoo, /bin/systemctl status odoo.service, /bin/systemctl is-active odoo, /bin/systemctl is-active odoo.service
EOF
sudo chmod 440 /etc/sudoers.d/ekarasev-odoo-restart
sudo visudo -cf /etc/sudoers.d/ekarasev-odoo-restart
sudo -n systemctl is-active odoo
'
```

Проверка с Mac без TTY:

```bash
ssh juntoya-odoo 'sudo -n systemctl restart odoo && sleep 3 && sudo -n systemctl is-active odoo'
```

Дальше агент сам: rsync → `sudo -n systemctl restart odoo` → XML-RPC upgrade → QA.
