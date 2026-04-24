# Laboratorio LDAP Integracion

## ¿Qué es LDAP?

LDAP (Lightweight Directory Access Protocol) es un protocolo que permite administrar directorios de red centralizados para usuarios, grupos, permisos y autenticación.

Se utiliza en empresas para controlar accesos de forma centralizada.

---

## Arquitectura creada

Servidor LDAP instalado en Ubuntu WSL.

Dominio principal:

dc=localdomain

Estructura creada:

dc=localdomain
└── ou=Finanzas
    └── uid=Fin1

---

## Comandos utilizados

### Verificar dominio

```bash
sudo slapcat
