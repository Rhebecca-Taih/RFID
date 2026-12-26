<img src="./assets/readme/cabecalho.svg" width="100%" alt="Automação RFID: seis robôs, um setor inteiro, cada robô entrega ao próximo, da fila à etiqueta impressa"/>

<br>

<div align="center">
  <samp>
    Seis robôs em Python que automatizam, por etapas,<br>
    o trabalho de um setor inteiro de operações RFID.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Selenium-000000?style=for-the-badge&logo=selenium&logoColor=deaaf9" alt="Selenium"/>
  <img src="https://img.shields.io/badge/Excel_·_win32com-000000?style=for-the-badge&logo=microsoftexcel&logoColor=deaaf9" alt="Excel · win32com"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="./assets/readme/esteira.svg" width="100%" alt="Esteira de pedidos animada: o Preparador monta a fila, o Aprovador confere e aprova, e a Impressão imprime a etiqueta"/>
  <br>
  <sub>A esteira de pedidos: cada robô entrega o trabalho ao próximo por meio de arquivos</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="./assets/readme/icone-info-5.svg" alt=""/> Um setor da cadeia de suprimentos operava inteiramente à mão: aprovação de pedidos de etiqueta RFID em um portal web, manutenção da base mestra de pedidos e do histórico de indicadores, e a garantia de que os arquivos certos chegavam às pastas de envio, tudo conferido e copiado manualmente, todos os dias. A automação foi construída por etapas: cada robô cobre uma parte do fluxo, e qualquer máquina da rede retoma o processamento de onde a anterior parou.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <a href="Automa%C3%A7%C3%A3o%20Base%20Geral/"><img src="./assets/readme/robo-base-geral.svg" width="412" alt="Base Geral: Baixa os arquivos de origem, cruza os dados e sincroniza a base mestra de pedidos, fonte dos indicadores do setor."/></a>
  <a href="Automa%C3%A7%C3%A3o%20Agendamento/"><img src="./assets/readme/robo-agendamento.svg" width="412" alt="Agendamento: Mantém a versão mais recente do arquivo de agendamento na pasta de envio, sempre com nome fixo."/></a>
  <a href="Controle%20KPI%20OneDrive/"><img src="./assets/readme/robo-controle-kpi.svg" width="412" alt="Controle KPI: Mantém os arquivos de indicadores atualizados nas pastas sincronizadas, para o SharePoint refletir o dado mais recente."/></a>
  <a href="Rob%C3%B4s%20Bureau/Preparador/"><img src="./assets/readme/robo-preparador.svg" width="412" alt="Preparador: A partir de uma data e um setor, atualiza a consulta, valida os fornecedores e entrega a fila pronta para a aprovação."/></a>
  <a href="Rob%C3%B4s%20Bureau/Aprovador/"><img src="./assets/readme/robo-aprovador.svg" width="412" alt="Aprovador: Abre cada pedido no portal, confere artigo, quantidade e modelo, aprova os que estão de acordo e registra o status."/></a>
  <a href="Rob%C3%B4s%20Bureau/Impress%C3%A3o/"><img src="./assets/readme/robo-impressao.svg" width="412" alt="Impressão: Configura etiqueta e impressora, imprime no portal cada pedido aprovado e registra o status de cada impressão."/></a>
  <br>
  <sub>Cada cartão abre a pasta do robô, com a documentação própria</sub>
</div>

<br>

<img align="left" width="36" src="./assets/readme/icone-ideia.svg" alt=""/> Ideias não finalizadas, sem código publicado:<br><br>

<img align="left" width="36" src="./assets/readme/icone-ideia.svg" alt=""/> **Finalizador:** enviar o resultado aprovado à planilha online oficial e manter um backup consolidado na rede.<br><br>

<img align="left" width="36" src="./assets/readme/icone-ideia.svg" alt=""/> **Bip:** conferir no portal web os pedidos impressos de um lote e registrar o resultado da conferência de cada pedido.

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="./assets/readme/icone-trava.svg" alt=""/> **Lock distribuído com heartbeat:** apenas uma máquina executa um robô por vez, e o lock expira automaticamente quando a máquina ativa deixa de responder.

<img align="left" width="36" src="./assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação em tempo de execução:** em uma máquina nova, o robô instala as próprias dependências por trás de uma tela de progresso e copia o Chrome e o Chromedriver da rede na primeira execução.

<img align="left" width="36" src="./assets/readme/icone-lupa.svg" alt=""/> **Diagnóstico completo:** cada ocorrência no portal gera uma pasta com captura de tela, HTML da página, seletores carregados e exceção do Selenium, organizada por data e removida após dez dias.

<img align="left" width="36" src="./assets/readme/icone-codigo.svg" alt=""/> **Seletores em arquivo JSON separado:** quando o portal muda, ajusta-se o JSON, não o código. Cada clique acontece em um único comando JavaScript atômico (localizar, rolar até a vista e clicar).

<img align="left" width="36" src="./assets/readme/icone-desfazer.svg" alt=""/> **Retomada de lote:** o resultado parcial é salvo quando a sessão do navegador é encerrada, e a nova tentativa continua do ponto em que parou.

<img align="left" width="36" src="./assets/readme/icone-nuvem.svg" alt=""/> **Continuidade sem rede:** os robôs seguem gravando localmente e registram o período de indisponibilidade da pasta de rede.

<img align="left" width="36" src="./assets/readme/icone-lua.svg" alt=""/> **Pausa noturna:** encerra às 20h e retoma às 7h30, sem finalizar o processo.<br><br>

<img align="left" width="36" src="./assets/readme/icone-atualizar.svg" alt=""/> **Retentativa com backoff** em todo download e cópia de arquivo.<br><br>

<img align="left" width="36" src="./assets/readme/icone-janela.svg" alt=""/> **Aplicação na bandeja do sistema**, com janela de histórico em tempo real e tema escuro, construída em customtkinter.

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="./assets/readme/etapa-ao-iniciar-o-dia.svg" width="412" alt="1. Ao iniciar o dia: Baixa os arquivos de origem; Cruza os dados e atualiza a base mestra; Copia o agendamento mais recente; Atualiza os arquivos de indicadores"/>
  <img src="./assets/readme/etapa-ao-preparar-a-fila.svg" width="412" alt="2. Ao preparar a fila: Recebe a data e o setor; Atualiza a consulta de pedidos; Valida os fornecedores; Entrega a fila ao Aprovador"/>
  <img src="./assets/readme/etapa-ao-aprovar-no-portal.svg" width="412" alt="3. Ao aprovar no portal: Abre cada pedido da fila; Confere artigo, quantidade e modelo; Aprova os que estão de acordo; Avisa o fim do ciclo ao Preparador"/>
  <img src="./assets/readme/etapa-ao-imprimir-os-pedidos.svg" width="412" alt="4. Ao imprimir os pedidos: Recebe data, setor, etiqueta e impressora; Configura a etiqueta no portal; Imprime cada pedido aprovado; Registra o status por data e setor"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="./assets/readme/icone-info.svg" alt=""/> Os robôs dependem da rede corporativa, de planilhas internas e de um portal web de pedidos. Não são executáveis fora desse ambiente, nem para teste. Este repositório está publicado como peça de portfólio.

<div align="center">
  <img src="./assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="./assets/readme/ferramenta-chrome-e-chromedriver.svg" width="412" alt="Chrome e Chromedriver: navegação no portal web"/>
  <img src="./assets/readme/ferramenta-microsoft-excel.svg" width="412" alt="Microsoft Excel: atualização de consultas via win32com"/>
  <img src="./assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="./assets/readme/icone-engrenagem.svg" alt=""/> A configuração real de cada robô fica em um `.env` (não versionado), na pasta do robô ou em `Config_Cg/`. Referências em cada `env.exemplo`.

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="./assets/readme/stack-python.svg" width="98" alt="Python"/>
  <img src="./assets/readme/stack-selenium.svg" width="98" alt="Selenium"/>
  <img src="./assets/readme/stack-pandas.svg" width="98" alt="pandas"/>
  <img src="./assets/readme/stack-excel.svg" width="98" alt="Excel"/>
  <img src="./assets/readme/stack-chrome.svg" width="98" alt="Chrome"/>
  <img src="./assets/readme/stack-windows.svg" width="98" alt="Windows"/>
  <img src="./assets/readme/stack-customtkinter.svg" width="98" alt="customtkinter"/>
  <img src="./assets/readme/stack-pystray.svg" width="98" alt="pystray"/>
</div>

<br>
<br>

<div align="center">
  <samp>Feito por <a href="https://linkedin.com/in/rhebecca-tainara">Rhebecca Santos</a></samp>
  <br>
  <sub>Licença em <a href="./LICENSE">LICENSE</a></sub>
</div>

<br>

<img src="./assets/readme/rodape.svg" width="100%" alt=""/>
