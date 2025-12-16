# Ansible Local Lab

Este repositório contém um **laboratório prático de Ansible**, executado localmente via **WSL (Ubuntu)**, com foco em fundamentos reais de automação de infraestrutura.

O lab foi desenvolvido para consolidar conceitos essenciais como inventário, playbook, roles, variáveis, templates e Ansible Facts.

---

## 🎯 Objetivo

Automatizar uma configuração básica de sistema Linux utilizando Ansible, rodando no próprio computador (localhost), sem uso de VMs ou cloud.

---

## 🧱 Estrutura do projeto

```text
project-lab-ansible/
├── inventory/
│   └── host.ini
├── roles/
│   └── common/
│       ├── tasks/
│       │   └── main.yml
│       ├── templates/
│       │   └── motd.j2
│       └── vars/
│           └── main.yml
├── site.yml
└── README.md
