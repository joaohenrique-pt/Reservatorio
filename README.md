# Importando a biblioteca colorama
from colorama import Fore, Style, init

# Inicializa o colorama
init(autoreset=True)

# Lista com os níveis do reservatório
niveis = [1, 2, 3, 4, 5]

# Dicionário com mensagens e cores associadas
def definir_cor_e_mensagem(nivel):
    if nivel == 1:
        return Fore.RED, "Muito baixo (crítico)"
    elif nivel == 2:
        return Fore.YELLOW, "Baixo"
    elif nivel == 3:
        return Fore.GREEN, "Médio"
    elif nivel == 4:
        return Fore.CYAN, "Alto"
    elif nivel == 5:
        return Fore.BLUE, "Muito alto (alerta)"
    else:
        return Fore.WHITE, "Nível desconhecido"

# Função para exibir o status do reservatório
def exibir_status():
    print("=== Monitoramento do Reservatório ===\n")
    
    for nivel in niveis:
        cor, mensagem = definir_cor_e_mensagem(nivel)
        print(cor + f"Nível {nivel}: {mensagem}")
    
    # Restaura o estilo padrão
    print(Style.RESET_ALL)

# Executando o programa
exibir_status()
