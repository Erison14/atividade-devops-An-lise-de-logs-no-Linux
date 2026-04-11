# atividade-devops-Analise-de-logs-no-Linux 




# Laboratório de Análise de Logs no Linux

Este repositório contém as resoluções da Lista 5 de análise de logs e automação. Todo o trabalho prático foi desenvolvido e testado utilizando o terminal do **Google Cloud Shell** (ambiente Linux/Ubuntu).

### Ferramentas Utilizadas
* **Google Cloud Shell:** Usado como máquina virtual Linux para rodar os testes sem problemas de compatibilidade.
* **Bash Shell:** Interpretador de comandos onde os scripts foram escritos e executados.

### Comandos Utilizados e Suas Funções

Durante o laboratório, usei os seguintes comandos de terminal para resolver as questões de observação, análise e automação:

* `mkdir -p`: Usei para criar a pasta `lab_logs` onde os arquivos ficariam salvos.
* `ls -la`: Comando usado no Nível 1 para listar todos os arquivos dentro da pasta e confirmar que os logs foram gerados corretamente com seus respectivos tamanhos.
* `tail -f`: Usei para monitorar os arquivos de log em tempo real. O `-f` faz com que o terminal fique "escutando" e mostre na hora se uma linha nova for adicionada.
* `grep`: O comando principal do laboratório. Usei para filtrar e caçar os erros dentro dos textos.
  * `grep -i`: Ignora letras maiúsculas e minúsculas na hora de buscar (ex: acha "error" e "ERROR").
  * `grep -q`: Modo silencioso. Usei dentro dos scripts `if/then` para ele apenas verificar se a palavra existe sem imprimir nada solto na tela.
  * `grep -c`: Usei para contar quantas vezes um erro específico aconteceu.
* `chmod +x`: Comando fundamental que usei para dar permissão de execução aos scripts `.sh` que criei. Sem ele, o Linux daria erro de permissão negada.
* `./`: Usado para executar os scripts que estavam na minha pasta atual (ex: `./auto-heal.sh`).
* `cat << 'EOF' >`: Usei para escrever os scripts e blocos de texto diretamente pelo terminal de forma mais rápida, sem precisar abrir um editor de texto como o nano.
