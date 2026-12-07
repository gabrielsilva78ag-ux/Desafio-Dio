# Scanner de Portas TCP

Projeto criado em Python para verificar portas abertas em uma rede.

## Tecnologia
- Python

## Execução
python scanner.py --target 127.0.0.1
import socket
from datetime import datetime

target = "127.0.0.1"

print("=" * 40)
print("       SCANNER DE PORTAS TCP")
print("=" * 40)

print(f"\nAlvo: {target}")
print("Iniciando análise...\n")

portas = [21, 22, 80, 443, 3306, 8080]

for porta in portas:
    conexao = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    conexao.settimeout(1)

    resultado = conexao.connect_ex((target, porta))

    if resultado == 0:
        print(f"[ABERTA] Porta {porta}")
    else:
        print(f"[FECHADA] Porta {porta}")

    conexao.close()

print("\nAnálise finalizada!")
print("Data:", datetime.now().strftime("%d/%m/%Y %H:%M:%S"))


