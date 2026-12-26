<img src="../../assets/readme/preparador/cabecalho.svg" width="100%" alt="Preparador: escolher a data e o setor, a consulta se atualiza, a fila sai pronta"/>

<br>

<div align="center">
  <samp>
    A partir de uma data e um setor, atualiza a consulta<br>
    de pedidos e entrega a fila pronta para a aprovação.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Excel_·_win32com-000000?style=for-the-badge&logo=microsoftexcel&logoColor=deaaf9" alt="Excel · win32com"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../../assets/readme/preparador/esteira.svg" width="100%" alt="Esteira de pedidos animada, com o Preparador em destaque: o Preparador monta a fila, o Aprovador confere e aprova, e a Impressão imprime a etiqueta"/>
  <br>
  <sub>Primeira etapa da esteira de pedidos</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../../assets/readme/icone-info-3.svg" alt=""/> Primeira etapa da esteira de pedidos: a partir de uma data e um setor escolhidos na tela, o Preparador atualiza a consulta, valida os fornecedores e monta a fila que o Aprovador processa em seguida, sem edição manual de fórmulas ou planilhas.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="../../assets/readme/preparador/cartao-consulta-de-pedidos.svg" width="412" alt="Consulta de pedidos: Data e setor na tela; Consulta atualizada pelo Excel; Dados conferidos antes da fila; Fornecedor novo em revisão"/>
  <img src="../../assets/readme/preparador/cartao-entrega.svg" width="412" alt="Entrega: Fila enviada ao Aprovador; Tempo decorrido na tela; Sinal de fim do ciclo; Opção de seguir sem o sinal"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../../assets/readme/icone-engrenagem.svg" alt=""/> **Automação de Excel via win32com:** atualiza a consulta (`RefreshAll`) e confere se os dados trazidos correspondem ao esperado antes de seguir.

<img align="left" width="36" src="../../assets/readme/icone-olho.svg" alt=""/> **Validação de fornecedor:** pausa e mostra uma tela de revisão quando encontra um fornecedor ainda não mapeado.

<img align="left" width="36" src="../../assets/readme/icone-relogio.svg" alt=""/> **Espera não bloqueante pelo Aprovador:** mostra o tempo decorrido enquanto aguarda o sinal de conclusão, com a opção de seguir a qualquer momento.

<img align="left" width="36" src="../../assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação:** dependências instaladas na primeira execução, com progresso visível na tela.<br><br>

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../../assets/readme/preparador/etapa-ao-clicar-em-processar.svg" width="412" alt="1. Ao clicar em Processar: Recebe a data e o setor; Atualiza a consulta no Excel; Ajusta a fórmula da última coluna"/>
  <img src="../../assets/readme/preparador/etapa-ao-validar-os-dados.svg" width="412" alt="2. Ao validar os dados: Confere se vieram os dados esperados; Localiza fornecedor ainda não mapeado; Abre a tela de revisão, se preciso"/>
  <img src="../../assets/readme/preparador/etapa-ao-entregar-a-fila.svg" width="412" alt="3. Ao entregar a fila: Copia o resultado para o Aprovador; Mostra o tempo de espera; Permite seguir a qualquer momento"/>
  <img src="../../assets/readme/preparador/etapa-ao-receber-o-sinal.svg" width="412" alt="4. Ao receber o sinal: Libera a tela para a próxima data; Mostra o motivo de um ciclo parado"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="../../assets/readme/icone-info.svg" alt=""/> Este robô depende da rede corporativa e não é executável fora desse ambiente, nem para teste. Este repositório está publicado como peça de portfólio.

<div align="center">
  <img src="../../assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="../../assets/readme/ferramenta-microsoft-excel.svg" width="412" alt="Microsoft Excel: atualização de consultas via win32com"/>
  <img src="../../assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
  <img src="../../assets/readme/ferramenta-rede-corporativa.svg" width="412" alt="Rede corporativa: pastas, planilhas e portal internos"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="../../assets/readme/icone-engrenagem.svg" alt=""/> A configuração real fica em `Config_Cg/.env` (não versionado), compartilhada pelos três robôs da esteira. Referências em [`env.exemplo`](../Config_Cg/env.exemplo).

<div align="center">
  <img src="../../assets/readme/preparador/ajuste-fornecedores.svg" width="412" alt="Fornecedores. CAMINHO_FORNECEDORES: planilha de fornecedores conhecidos"/>
  <img src="../../assets/readme/preparador/ajuste-tela.svg" width="412" alt="Tela. SETORES_PREPARADOR: setores da tela, separados por vírgula"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="../../assets/readme/stack-python.svg" width="98" alt="Python"/>
  <img src="../../assets/readme/stack-excel.svg" width="98" alt="Excel"/>
  <img src="../../assets/readme/stack-windows.svg" width="98" alt="Windows"/>
  <img src="../../assets/readme/stack-customtkinter.svg" width="98" alt="customtkinter"/>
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
