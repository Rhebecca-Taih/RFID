<img src="../../assets/readme/aprovador/cabecalho.svg" width="100%" alt="Aprovador: cada pedido conferido no portal, aprova só o que está de acordo, retoma de onde parou"/>

<br>

<div align="center">
  <samp>
    Abre cada pedido da fila no portal web, confere artigo,<br>
    quantidade e modelo, e aprova os que estão de acordo.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Selenium-000000?style=for-the-badge&logo=selenium&logoColor=deaaf9" alt="Selenium"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../../assets/readme/aprovador/esteira.svg" width="100%" alt="Esteira de pedidos animada, com o Aprovador em destaque: o Preparador monta a fila, o Aprovador confere e aprova, e a Impressão imprime a etiqueta"/>
  <br>
  <sub>Segunda etapa da esteira de pedidos</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../../assets/readme/icone-info-5.svg" alt=""/> Segunda etapa da esteira de pedidos. Antes desta automação, cada pedido de etiqueta RFID era aberto manualmente no portal para verificar se o artigo e a quantidade correspondiam ao planejado. O Aprovador processa a fila entregue pelo Preparador, aprova os pedidos que estão de acordo, ajusta a quantidade quando necessário e encaminha para revisão humana os pedidos com mais de uma linha ou com sinal de inconsistência.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="../../assets/readme/aprovador/cartao-conferencia.svg" width="412" alt="Conferência: Artigo, quantidade e modelo; Aprovação direto no portal; Ajuste de quantidade; Histórico por versão e data"/>
  <img src="../../assets/readme/aprovador/cartao-revisao-manual.svg" width="412" alt="Revisão manual: Pedidos com mais de uma linha; Pedidos duplicados isolados; Sinais de inconsistência; Aviso de fim de ciclo"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../../assets/readme/icone-clique.svg" alt=""/> **Cliques atômicos via JavaScript:** localizar o elemento, rolar até a área visível e clicar acontecem em um único comando, executado pelo próprio navegador.

<img align="left" width="36" src="../../assets/readme/icone-desfazer.svg" alt=""/> **Retomada de ciclo:** a nova tentativa lê o resultado parcial já salvo e pula os pedidos resolvidos, em vez de reprocessar a fila inteira.

<img align="left" width="36" src="../../assets/readme/icone-lupa.svg" alt=""/> **Diagnóstico completo:** cada ocorrência no portal gera uma pasta organizada por data, com captura de tela, HTML da página e os seletores carregados naquele instante.

<img align="left" width="36" src="../../assets/readme/icone-codigo.svg" alt=""/> **Seletores em camadas:** cada campo tem um XPath principal e um de reserva, em um JSON recarregado a cada ciclo; o uso da reserva fica registrado e indica qual seletor revisar primeiro.

<img align="left" width="36" src="../../assets/readme/icone-lua.svg" alt=""/> **Pausa noturna automática:** encerra às 20h e retoma às 7h30.<br><br>

<img align="left" width="36" src="../../assets/readme/icone-trava.svg" alt=""/> **Lock distribuído com heartbeat:** apenas uma máquina processa por vez; se a máquina ativa parar de responder por mais de duas horas, outra assume automaticamente.

<img align="left" width="36" src="../../assets/readme/icone-nuvem.svg" alt=""/> **Continuidade sem rede:** o ciclo principal é supervisionado e reiniciado quando necessário; sem acesso à rede, os registros seguem em uma pasta local, e o log principal indica o período de indisponibilidade.

<img align="left" width="36" src="../../assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação:** dependências e cópia do Chrome e do Chromedriver da rede na primeira execução de cada máquina, com progresso visível na tela.

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../../assets/readme/aprovador/etapa-ao-receber-uma-fila.svg" width="412" alt="1. Ao receber uma fila: Detecta a entrega do Preparador; Abre o navegador e entra no portal; Navega até a lista de pedidos"/>
  <img src="../../assets/readme/aprovador/etapa-ao-conferir-cada-pedido.svg" width="412" alt="2. Ao conferir cada pedido: Compara artigo, quantidade e modelo; Registra o que já avançou no portal; Separa os de várias linhas para revisão"/>
  <img src="../../assets/readme/aprovador/etapa-ao-decidir.svg" width="412" alt="3. Ao decidir: Aprova o que está de acordo; Ajusta a quantidade, quando necessário; Reprova o artigo divergente"/>
  <img src="../../assets/readme/aprovador/etapa-ao-terminar-o-lote.svg" width="412" alt="4. Ao terminar o lote: Grava o histórico de aprovação; Entrega o resultado à Impressão; Avisa o fim do ciclo ao Preparador"/>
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

<img align="left" width="36" src="../../assets/readme/icone-engrenagem.svg" alt=""/> A configuração real fica em `Config_Cg/.env` (não versionado), compartilhada pelos três robôs da esteira. Referências em [`env.exemplo`](../Config_Cg/env.exemplo).

<div align="center">
  <img src="../../assets/readme/aprovador/ajuste-portal.svg" width="412" alt="Portal. PORTAL_USER / PORTAL_SENHA: credenciais do portal de pedidos; PORTAL_URL_LOGIN: endereço de login; PORTAL_SITE: site escolhido depois do login"/>
  <img src="../../assets/readme/aprovador/ajuste-rede.svg" width="412" alt="Rede. CAMINHO_REDE_BIN: Chrome e Chromedriver da primeira execução"/>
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
