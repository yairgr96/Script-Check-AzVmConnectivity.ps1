# Script-Check-AzVmConnectivity.ps1
Dado una VM, valida estado, IPs, NSG (efectivo), rutas (efectivas), prueba puertos (públicos) y, si hay Network Watcher, ejecuta IP Flow Verify para saber si el NSG permitiría o bloquearía tráfico a puertos específicos.
