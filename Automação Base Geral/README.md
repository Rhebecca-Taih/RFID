<img src="../assets/readme/base-geral/cabecalho.svg" width="100%" alt="Base Geral: a base mestra sempre em dia, cada pedido na aba certa, sem conferência manual"/>

<br>

<div align="center">
  <samp>
    Sincroniza as planilhas de origem com a base mestra<br>
    de pedidos na rede, em ciclo contínuo.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Selenium-000000?style=for-the-badge&logo=selenium&logoColor=deaaf9" alt="Selenium"/>
  <img src="https://img.shields.io/badge/Excel_·_win32com-000000?style=for-the-badge&logo=microsoftexcel&logoColor=deaaf9" alt="Excel · win32com"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../assets/readme/base-geral/caminho.svg" width="100%" alt="Caminho dos dados: o robô baixa os arquivos de origem, compara com a base mestra e grava só o que mudou"/>
  <br>
  <sub>O caminho dos dados, das planilhas de origem à base mestra</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-info-3.svg" alt=""/> A base mestra de pedidos alimenta os indicadores do setor e precisa refletir, o mais próximo possível do tempo real, o que está nas planilhas de origem do SharePoint e do Google Sheets. Este robô automatiza essa sincronização: compara pedido a pedido, grava só o que mudou e direciona cada um para a aba certa.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="../assets/readme/base-geral/cartao-sincronizacao.svg" width="412" alt="Sincronização: Ciclo contínuo automático; Comparação pedido a pedido; Pedidos sem duplicação; Pausa noturna automática"/>
  <img src="../assets/readme/base-geral/cartao-seguranca-dos-dados.svg" width="412" alt="Segurança dos dados: Cópia antes de cada exclusão; Lista de excluídos por dia; Gravação isolada por aba; Aba por motivo e categoria"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-trava.svg" alt=""/> **Exclusão segura:** antes de remover um pedido que saiu da origem, salva a lista de excluídos e uma cópia completa da base, versionadas por dia; a exclusão só acontece com essa cópia pronta.

<img align="left" width="36" src="../assets/readme/icone-atualizar.svg" alt=""/> **Retentativa com espera crescente:** até três tentativas de download por arquivo de origem, com intervalo maior a cada nova tentativa.

<img align="left" width="36" src="../assets/readme/icone-grupos.svg" alt=""/> **Classificação isolada por aba:** leitura e gravação de cada aba acontecem em blocos independentes, e cada aba é sincronizada por conta própria.

<img align="left" width="36" src="../assets/readme/icone-nuvem.svg" alt=""/> **Continuidade sem rede:** o ciclo principal é supervisionado e reiniciado quando necessário; sem acesso à rede, os registros seguem em uma pasta local, e o log principal indica o período de indisponibilidade.

<img align="left" width="36" src="../assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação:** dependências e cópia do Chrome e do Chromedriver da rede na primeira execução de cada máquina, com progresso visível na tela.

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../assets/readme/base-geral/etapa-ao-iniciar-o-ciclo.svg" width="412" alt="1. Ao iniciar o ciclo: Baixa os arquivos de origem; Tenta cada download até três vezes; Limpa espaços, formatos e datas; Usa pedido, artigo e data como chave"/>
  <img src="../assets/readme/base-geral/etapa-ao-comparar-os-pedidos.svg" width="412" alt="2. Ao comparar os pedidos: Atualiza a linha que mudou; Adiciona o pedido novo no final; Ignora o que já está igual; Remove, com cópia, o que saiu da origem"/>
  <img src="../assets/readme/base-geral/etapa-ao-classificar-cada-um.svg" width="412" alt="3. Ao classificar cada um: Separa os pedidos agendados; Separa os pedidos fora de agenda; Reúne os pedidos do parceiro logístico; Separa os pedidos sem impressão"/>
  <img src="../assets/readme/base-geral/etapa-ao-gravar-na-base.svg" width="412" alt="4. Ao gravar na base: Monta o resultado em arquivo temporário; Grava na base mestra pelo Excel; Envia o arquivo final para a rede; Mantém o registro local sem a rede"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-info.svg" alt=""/> Este robô depende da rede corporativa e das planilhas de origem e não é executável fora desse ambiente, nem para teste. Este repositório está publicado como peça de portfólio.

<div align="center">
  <img src="../assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="../assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
  <img src="../assets/readme/ferramenta-microsoft-excel.svg" width="412" alt="Microsoft Excel: atualização de consultas via win32com"/>
  <img src="../assets/readme/ferramenta-rede-corporativa.svg" width="412" alt="Rede corporativa: pastas, planilhas e portal internos"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-engrenagem.svg" alt=""/> A configuração real fica em `.env` (não versionado). Referências em [`env.exemplo`](./env.exemplo).<br><br>

<div align="center">
  <img src="../assets/readme/base-geral/ajuste-origens.svg" width="412" alt="Origens. LOGIN_EMAIL / LOGIN_SENHA: acesso às planilhas de origem; LINK_EMISSAO / LINK_ETIQUETAS: links dos arquivos de origem; NOME_ARQ_EMISSAO / NOME_ARQ_ETIQUETAS: nomes esperados dos arquivos baixados"/>
  <img src="../assets/readme/base-geral/ajuste-rede.svg" width="412" alt="Rede. CAMINHO_REDE: base mestra final; CATEGORIA_PARCEIRO: aba do parceiro logístico; CAMINHO_REDE_BIN: Chrome e Chromedriver da primeira execução"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="../assets/readme/stack-python.svg" width="98" alt="Python"/>
  <img src="../assets/readme/stack-selenium.svg" width="98" alt="Selenium"/>
  <img src="../assets/readme/stack-pandas.svg" width="98" alt="pandas"/>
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
  <sub><a href="./DOCUMENTACAO.md">Documentação técnica</a> · <a href="../README.md">Todos os robôs</a> · <a href="../LICENSE">Licença</a></sub>
</div>

<br>

<img src="../assets/readme/rodape.svg" width="100%" alt=""/>
