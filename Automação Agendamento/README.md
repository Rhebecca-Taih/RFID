<img src="../assets/readme/agendamento/cabecalho.svg" width="100%" alt="Agendamento: sempre a versão mais recente, um nome fixo no destino, de olho na pasta de rede"/>

<br>

<div align="center">
  <samp>
    Mantém a versão mais recente do arquivo de agendamento<br>
    na pasta de envio, sempre com nome fixo.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Windows-000000?style=for-the-badge&logo=windows11&logoColor=deaaf9" alt="Windows"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../assets/readme/agendamento/caminho.svg" width="100%" alt="Caminho do arquivo: o robô vigia a origem, copia o mais recente com nome fixo para a pasta de envio e confere a cópia"/>
  <br>
  <sub>O caminho do arquivo, da pasta de origem à pasta de envio</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-info-3.svg" alt=""/> A cópia do arquivo de agendamento de logística para a pasta de envio era feita manualmente, várias vezes ao dia. Este robô automatiza essa etapa e identifica a versão mais recente mesmo com vários arquivos na origem ao mesmo tempo.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="../assets/readme/agendamento/cartao-copia-certa.svg" width="412" alt="Cópia certa: Versão mais recente pela data; Nome fixo no destino; Tamanho conferido na cópia; Várias tentativas de cópia"/>
  <img src="../assets/readme/agendamento/cartao-operacao-continua.svg" width="412" alt="Operação contínua: Uma máquina ativa por vez; Início em qualquer máquina; Pausa das 20h às 7h30; Histórico guardado por 30 dias"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-trava.svg" alt=""/> **Lock distribuído com heartbeat:** apenas uma máquina processa por vez; se a máquina ativa parar de responder por mais de duas horas, outra assume automaticamente.

<img align="left" width="36" src="../assets/readme/icone-relogio.svg" alt=""/> **Chamadas de rede com limite de tempo:** listar, copiar e ler a data de modificação executam com um teto de tempo próprio, o que mantém o ciclo em andamento em conexões instáveis.

<img align="left" width="36" src="../assets/readme/icone-sino.svg" alt=""/> **Cópia ao retomar da pausa noturna:** a versão mais recente fica disponível no destino logo no início do dia.<br><br>

<img align="left" width="36" src="../assets/readme/icone-olho.svg" alt=""/> **Checagem periódica:** a cada 3 horas, a origem é comparada com o último arquivo copiado.<br><br>

<img align="left" width="36" src="../assets/readme/icone-nuvem.svg" alt=""/> **Continuidade sem rede:** o ciclo principal é supervisionado e reiniciado quando necessário; sem acesso à rede, os registros seguem em uma pasta local, e o log principal indica o período de indisponibilidade.

<img align="left" width="36" src="../assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação:** dependências instaladas na primeira execução, com progresso visível na tela.<br><br>

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../assets/readme/agendamento/etapa-a-cada-verificacao.svg" width="412" alt="1. A cada verificação: Lista os arquivos da origem; Localiza o mais recente pela data; Confere se a origem mudou"/>
  <img src="../assets/readme/agendamento/etapa-ao-detectar-mudanca.svg" width="412" alt="2. Ao detectar mudança: Aguarda um intervalo curto; Copia com o nome fixo; Confere o tamanho e registra"/>
  <img src="../assets/readme/agendamento/etapa-a-cada-3-horas.svg" width="412" alt="3. A cada 3 horas: Compara a origem com a última cópia; Registra o resultado da comparação; Guarda o histórico por 30 dias"/>
  <img src="../assets/readme/agendamento/etapa-ao-fim-da-pausa-noturna.svg" width="412" alt="4. Ao fim da pausa noturna: Retoma sozinho às 7h30; Copia a versão mais recente; Volta a vigiar a origem"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-info.svg" alt=""/> Este robô depende da rede corporativa e não é executável fora desse ambiente, nem para teste. Este repositório está publicado como peça de portfólio.

<div align="center">
  <img src="../assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="../assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
  <img src="../assets/readme/ferramenta-rede-corporativa.svg" width="412" alt="Rede corporativa: pastas, planilhas e portal internos"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-engrenagem.svg" alt=""/> A configuração real fica em `Config_Cg/.env` (não versionado). Referências em [`env.exemplo`](./Config_Cg/env.exemplo).<br><br>

<div align="center">
  <img src="../assets/readme/agendamento/ajuste-pastas.svg" width="412" alt="Pastas. ORIGEM_PASTA / ORIGEM_PADRAO: pasta e padrão de nome dos arquivos; DESTINO_PASTA / NOME_DESTINO: pasta e nome fixo da cópia"/>
  <img src="../assets/readme/agendamento/ajuste-ritmo.svg" width="412" alt="Ritmo. MINUTOS_ESPERA: minutos entre detectar e copiar; INTERVALO_CHECK: segundos entre as verificações; MAX_TENTATIVAS: tentativas de cópia"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="../assets/readme/stack-python.svg" width="98" alt="Python"/>
  <img src="../assets/readme/stack-windows.svg" width="98" alt="Windows"/>
  <img src="../assets/readme/stack-customtkinter.svg" width="98" alt="customtkinter"/>
  <img src="../assets/readme/stack-pystray.svg" width="98" alt="pystray"/>
</div>

<br>
<br>

<div align="center">
  <samp>Feito por <a href="https://linkedin.com/in/rhebecca-tainara">Rhebecca Santos</a></samp>
  <br>
  <sub><a href="./DOCUMENTACAO.md">Documentação técnica</a> · <a href="../README.md">Todos os robôs</a> · <a href="../LICENSE">Licença</a></sub>
</div>

<br>

<img src="../assets/readme/rodape.svg" width="100%" alt=""/>
