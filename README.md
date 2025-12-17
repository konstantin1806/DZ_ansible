# DZ_ansible

1. Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"
  config.vm.network "forwarded_port", guest: 8080, host: 8080
  
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "ansible/playbook.yml"
    ansible.extra_vars = {
      nginx_port: 8080
    }
  end
end
```

2. Ansible playbook (ansible/playbook.yml)

```yaml
---
- name: Deploy Nginx
  hosts: all
  become: yes
  vars_files:
    - vars/default.yml

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
      notify:
        - Start Nginx

    - name: Create Nginx config from template
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/default
        owner: root
        group: root
        mode: '0644'
      notify:
        - Restart Nginx

    - name: Enable Nginx service
      systemd:
        name: nginx
        enabled: yes

  handlers:
    - name: Start Nginx
      systemd:
        name: nginx
        state: started

    - name: Restart Nginx
      systemd:
        name: nginx
        state: restarted
```

3. Jinja2 шаблон конфигурации Nginx (ansible/templates/nginx.conf.j2)

```nginx
server {
    listen {{ nginx_port }} default_server;
    listen [::]:{{ nginx_port }} default_server;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

4. Файл переменных (ansible/vars/default.yml)

```yaml
nginx_port: 8080
