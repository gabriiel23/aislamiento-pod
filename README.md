# Aislamiento a nivel de Pod con NetworkPolicy — Fase 2

## Integrantes
- Gabriel Díaz
- Juan Campana

## Condición elegida
Salud Mental → Notificaciones: **PERMITIDO** (Salud Mental inicia la conexión para solicitar el envío de recordatorios de citas/seguimiento).
Notificaciones → Salud Mental: **BLOQUEADO** (Notificaciones no necesita ni debe leer información clínica).

## Condición avanzada elegida
Opción A — Auditoría externa. El sistema de auditoría (namespace `auditoria-externa`) puede consultar el log de accesos (`accesos-log`, namespace `salud-mental`), pero no tiene acceso al servicio con información clínica (`salud-mental-api`).

## Descripción breve de la solución
Se aplicó una política `default-deny-all` sobre el namespace `salud-mental` (bloquea todo el tráfico de ingreso y egreso por defecto), más una excepción para DNS (`allow-dns`) y dos excepciones explícitas:
- `allow-egreso-notificaciones`: permite que el pod `salud-mental-api` inicie conexión saliente hacia el namespace `notificaciones`, puerto 8080.
- `allow-auditoria-accesos`: permite que el namespace `auditoria-externa` se conecte únicamente al pod `accesos-log` (no al `salud-mental-api`), puerto 8080.

## Instrucciones para ejecutar los manifiestos
1. Crear los namespaces:
```bash
   kubectl create ns salud-mental
   kubectl create ns notificaciones
   kubectl create ns auditoria-externa
```
2. Aplicar las políticas (en cualquier orden, todas viven en este repo):
```bash
   kubectl apply -f default-deny-all.yaml
   kubectl apply -f allow-dns.yaml
   kubectl apply -f allow-egreso-notificaciones.yaml
   kubectl apply -f allow-auditoria-accesos.yaml
```
3. Verificar:
```bash
   kubectl get networkpolicy -n salud-mental
```

## Informe
El informe completo (PDF) está en https://1drv.ms/b/c/8c688de8d00a61a3/IQB-a1djUzMCToxCA47YAQrcAf571Sod8GM9YVPIjdse14M?e=EQpben.