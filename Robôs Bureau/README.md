<img src="../assets/readme/robos-bureau/cabecalho.svg" width="100%" alt="Robôs Bureau: três robôs em sequência, um arquivo liga cada etapa, da consulta à etiqueta"/>

<br>

<div align="center">
  <samp>
    Três robôs em sequência automatizam<br>
    a aprovação e a impressão de pedidos.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Selenium-000000?style=for-the-badge&logo=selenium&logoColor=deaaf9" alt="Selenium"/>
  <img src="https://img.shields.io/badge/Excel_·_win32com-000000?style=for-the-badge&logo=microsoftexcel&logoColor=deaaf9" alt="Excel · win32com"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../assets/readme/robos-bureau/esteira.svg" width="100%" alt="Esteira de pedidos animada: o Preparador monta a fila, o Aprovador confere e aprova, e a Impressão imprime a etiqueta"/>
  <br>
  <sub>A esteira de pedidos: cada robô entrega o trabalho ao próximo por meio de arquivos</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-info-3.svg" alt=""/> Três robôs cuidam, em sequência, da etapa de aprovação e impressão de pedidos de etiqueta RFID: o Preparador monta a fila, o Aprovador confere e aprova no portal, e a Impressão configura e imprime o que foi aprovado. Cada um entrega o trabalho ao próximo por meio de arquivos.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <a href="Preparador/"><img src="../assets/readme/robos-bureau/robo-preparador.svg" width="412" alt="Preparador: A partir de uma data e um setor, atualiza a consulta, valida os fornecedores e entrega a fila pronta para a aprovação."/></a>
  <a href="Aprovador/"><img src="../assets/readme/robos-bureau/robo-aprovador.svg" width="412" alt="Aprovador: Abre cada pedido no portal, confere artigo, quantidade e modelo, aprova os que estão de acordo e registra o status."/></a>
  <a href="Impress%C3%A3o/"><img src="../assets/readme/robos-bureau/robo-impressao.svg" width="412" alt="Impressão: Configura etiqueta e impressora, imprime no portal cada pedido aprovado e registra o status de cada impressão."/></a>
  <br>
  <sub>Cada cartão abre a pasta do robô, com a documentação própria</sub>
</div>

<div align="center">
  <img src="../assets/readme/robos-bureau/cartao-trabalho-em-sequencia.svg" width="412" alt="Trabalho em sequência: Fila por data e setor; Aprovação automática; Impressão dos aprovados; Aviso de fim de ciclo"/>
  <img src="../assets/readme/robos-bureau/cartao-integracao.svg" width="412" alt="Integração: Comunicação por arquivo; Início em qualquer ordem; Configuração compartilhada; Histórico por data e setor"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-nota.svg" alt=""/> **Integração por arquivo:** a fila, o status do ciclo e o histórico de aprovação são o contrato entre os robôs; qualquer um pode ser aberto em qualquer ordem e espera o arquivo do anterior aparecer.

<img align="left" width="36" src="../assets/readme/icone-sino.svg" alt=""/> **Aviso de fim de ciclo:** o Aprovador sinaliza o fim de cada ciclo, e o Preparador libera a tela para o próximo lote.

<img align="left" width="36" src="../assets/readme/icone-pasta.svg" alt=""/> **Histórico versionado:** aprovação e impressão gravam o status de cada pedido em arquivos versionados por data e setor.

<img align="left" width="36" src="../assets/readme/icone-codigo.svg" alt=""/> **Seletores em JSON separado:** os XPaths do portal ficam fora do código e são recarregados a cada ciclo.<br><br>

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../assets/readme/robos-bureau/etapa-no-preparador.svg" width="412" alt="1. No Preparador: Recebe a data e o setor; Atualiza a consulta de pedidos; Entrega a fila ao Aprovador"/>
  <img src="../assets/readme/robos-bureau/etapa-no-aprovador.svg" width="412" alt="2. No Aprovador: Detecta a fila nova; Aprova os pedidos que estão de acordo; Sinaliza o fim do ciclo"/>
  <img src="../assets/readme/robos-bureau/etapa-ao-fim-de-cada-ciclo.svg" width="412" alt="3. Ao fim de cada ciclo: Libera a tela do Preparador; Grava o histórico de aprovação; Deixa o lote pronto para a Impressão"/>
  <img src="../assets/readme/robos-bureau/etapa-na-impressao.svg" width="412" alt="4. Na Impressão: Recebe data, setor, etiqueta e impressora; Imprime cada pedido no portal; Registra o status de cada um"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-info.svg" alt=""/> Os robôs dependem da rede corporativa, de planilhas internas e de um portal web de pedidos. Não são executáveis fora desse ambiente, nem para teste. Este repositório está publicado como peça de portfólio.

<div align="center">
  <img src="../assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="../assets/readme/ferramenta-chrome-e-chromedriver.svg" width="412" alt="Chrome e Chromedriver: navegação no portal web"/>
  <img src="../assets/readme/ferramenta-microsoft-excel.svg" width="412" alt="Microsoft Excel: atualização de consultas via win32com"/>
  <img src="../assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-engrenagem.svg" alt=""/> A configuração real fica em `Config_Cg/.env` (não versionado), compartilhado pelos três robôs; cada um lê apenas as variáveis de que precisa. Referências em [`env.exemplo`](./Config_Cg/env.exemplo).

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="../assets/readme/stack-python.svg" width="98" alt="Python"/>
  <img src="../assets/readme/stack-selenium.svg" width="98" alt="Selenium"/>
  <img src="../assets/readme/stack-excel.svg" width="98" alt="Excel"/>
  <img src="../assets/readme/stack-chrome.svg" width="98" alt="Chrome"/>
  <img src="../assets/readme/stack-windows.svg" width="98" alt="Windows"/>
  <img src="../assets/readme/stack-customtkinter.svg" width="98" alt="customtkinter"/>
  <img src="../assets/readme/stack-pystray.svg" width="98" alt="pystray"/>
</div>

<br>
<br>

<div align="center">
  <samp>Feito por <a href="https://linkedin.com/in/rhebecca-tainara">Rhebecca Santos</a></samp>
  <br>
  <sub><a href="../README.md">Todos os robôs</a> · <a href="../LICENSE">Licença</a></sub>
</div>

<br>

<img src="../assets/readme/rodape.svg" width="100%" alt=""/>
