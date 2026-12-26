<img src="../../assets/readme/impressao/cabecalho.svg" width="100%" alt="Impressão: do pedido aprovado à etiqueta, etiqueta e impressora na tela, imprime só o necessário"/>

<br>

<div align="center">
  <samp>
    Configura etiqueta e impressora e imprime, no portal web,<br>
    cada pedido aprovado do lote.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Selenium-000000?style=for-the-badge&logo=selenium&logoColor=deaaf9" alt="Selenium"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../../assets/readme/impressao/esteira.svg" width="100%" alt="Esteira de pedidos animada, com o robô de Impressão em destaque: o Preparador monta a fila, o Aprovador confere e aprova, e a Impressão imprime a etiqueta"/>
  <br>
  <sub>Terceira etapa da esteira de pedidos</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../../assets/readme/icone-info-3.svg" alt=""/> Terceira etapa da esteira de pedidos: a partir do que o Aprovador já aprovou, a Impressão configura etiqueta e impressora e imprime cada pedido diretamente no portal web. Nos pedidos já processados por fora, um critério próprio avalia se a impressão é necessária.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="../../assets/readme/impressao/cartao-impressao.svg" width="412" alt="Impressão: Data, setor e impressora na tela; Etiqueta configurada no portal; Pedidos aprovados impressos; Histórico por data e setor"/>
  <img src="../../assets/readme/impressao/cartao-analise.svg" width="412" alt="Análise: Necessidade de impressão; Etiquetas já impressas; Cópia local da base mestra; Critério para cada modo"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../../assets/readme/icone-clique.svg" alt=""/> **Cliques atômicos via JavaScript:** localizar o elemento, rolar até a área visível e clicar acontecem em um único comando, executado pelo próprio navegador.

<img align="left" width="36" src="../../assets/readme/icone-base.svg" alt=""/> **Cópia local somente leitura da base mestra:** a consulta acontece em uma cópia, e o arquivo de rede fica livre para o robô que grava nele.

<img align="left" width="36" src="../../assets/readme/icone-lupa.svg" alt=""/> **Consulta a planilha auxiliar:** confere, por setor, as etiquetas físicas já impressas.<br><br>

<img align="left" width="36" src="../../assets/readme/icone-codigo.svg" alt=""/> **Seletores em arquivo JSON separado:** quando o portal muda, o ajuste acontece no JSON, não no código.<br><br>

<img align="left" width="36" src="../../assets/readme/icone-trava.svg" alt=""/> **Lock distribuído com heartbeat:** apenas uma máquina processa por vez; se a máquina ativa parar de responder por mais de duas horas, outra assume automaticamente.

<img align="left" width="36" src="../../assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação:** dependências e cópia do Chrome e do Chromedriver da rede na primeira execução de cada máquina, com progresso visível na tela.

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../../assets/readme/impressao/etapa-ao-clicar-em-processar.svg" width="412" alt="1. Ao clicar em Processar: Recebe data, setor, etiqueta e impressora; Junta os ciclos aprovados do dia; Copia a base mestra para leitura"/>
  <img src="../../assets/readme/impressao/etapa-em-cada-pedido-aprovado.svg" width="412" alt="2. Em cada pedido aprovado: Configura a etiqueta e a impressora; Salva e confere a configuração; Imprime no portal"/>
  <img src="../../assets/readme/impressao/etapa-no-que-ja-foi-processado.svg" width="412" alt="3. No que já foi processado: Consulta as etiquetas já impressas; Avalia se a impressão é necessária; Classifica o pedido"/>
  <img src="../../assets/readme/impressao/etapa-ao-terminar-o-lote.svg" width="412" alt="4. Ao terminar o lote: Grava o histórico de impressão; Organiza por data e setor; Registra o status de cada pedido"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="../../assets/readme/icone-info.svg" alt=""/> Este robô depende da rede corporativa e do portal de pedidos e não é executável fora desse ambiente, nem para teste. Este repositório está publicado como peça de portfólio.

<div align="center">
  <img src="../../assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="../../assets/readme/ferramenta-chrome-e-chromedriver.svg" width="412" alt="Chrome e Chromedriver: navegação no portal web"/>
  <img src="../../assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
  <img src="../../assets/readme/ferramenta-rede-corporativa.svg" width="412" alt="Rede corporativa: pastas, planilhas e portal internos"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="../../assets/readme/icone-engrenagem.svg" alt=""/> A configuração real fica em `Config_Cg/.env` (não versionado), compartilhada pelos três robôs da esteira. Referências em [`env.exemplo`](../Config_Cg/env.exemplo). As credenciais e o endereço do portal são os mesmos do Aprovador.

<div align="center">
  <img src="../../assets/readme/impressao/ajuste-referencias.svg" width="412" alt="Referências. CAMINHO_REDE_BASE_GERAL: cópia de rede da base mestra; LINK_COLMEIA_ARTIGOS: planilha de etiquetas já impressas"/>
  <img src="../../assets/readme/impressao/ajuste-opcoes-da-tela.svg" width="412" alt="Opções da tela. MODELOS_ETIQUETA_IMPRESSAO: etiquetas disponíveis (opcional); IMPRESSORAS_DISPONIVEIS: impressoras disponíveis (opcional)"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="../../assets/readme/stack-python.svg" width="98" alt="Python"/>
  <img src="../../assets/readme/stack-selenium.svg" width="98" alt="Selenium"/>
  <img src="../../assets/readme/stack-chrome.svg" width="98" alt="Chrome"/>
  <img src="../../assets/readme/stack-excel.svg" width="98" alt="Excel"/>
  <img src="../../assets/readme/stack-windows.svg" width="98" alt="Windows"/>
  <img src="../../assets/readme/stack-customtkinter.svg" width="98" alt="customtkinter"/>
  <img src="../../assets/readme/stack-pystray.svg" width="98" alt="pystray"/>
</div>

<br>
<br>

<div align="center">
  <samp>Feito por <a href="https://linkedin.com/in/rhebecca-tainara">Rhebecca Santos</a></samp>
  <br>
  <sub><a href="./DOCUMENTACAO.md">Documentação técnica</a> · <a href="../../README.md">Todos os robôs</a> · <a href="../../LICENSE">Licença</a></sub>
</div>

<br>

<img src="../../assets/readme/rodape.svg" width="100%" alt=""/>
