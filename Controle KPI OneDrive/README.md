<img src="../assets/readme/controle-kpi/cabecalho.svg" width="100%" alt="Controle KPI: indicadores sempre atualizados, da rede para o SharePoint, quantas tarefas forem precisas"/>

<br>

<div align="center">
  <samp>
    Mantém cópias atualizadas dos indicadores em pastas<br>
    do OneDrive, para o SharePoint refletir o dado mais recente.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=deaaf9" alt="Python"/>
  <img src="https://img.shields.io/badge/Windows-000000?style=for-the-badge&logo=windows11&logoColor=deaaf9" alt="Windows"/>
  <img src="https://img.shields.io/badge/status-finalizado-8323B5?style=for-the-badge&labelColor=000000" alt="Status: finalizado"/>
</div>

<br>

<div align="center">
  <img src="../assets/readme/controle-kpi/caminho.svg" width="100%" alt="Caminho dos indicadores: o robô vigia os arquivos, copia o que mudou para o OneDrive e lê o status real de sincronização"/>
  <br>
  <sub>O caminho dos indicadores, da rede ao OneDrive</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-info-3.svg" alt=""/> Cada indicador do setor precisa de um arquivo sempre atualizado em uma pasta sincronizada pelo OneDrive, para o SharePoint refletir o dado mais recente. Este robô processa quantas tarefas forem configuradas, cada uma com a própria origem e o próprio destino.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="../assets/readme/controle-kpi/cartao-copia-dos-indicadores.svg" width="412" alt="Cópia dos indicadores: Quantas tarefas forem precisas; Cópia só quando a origem muda; Tamanho conferido na cópia; Sincronização manual na bandeja"/>
  <img src="../assets/readme/controle-kpi/cartao-onedrive.svg" width="412" alt="OneDrive: Status real de sincronização; Destino pelo usuário do Windows; Uma máquina ativa por vez; SharePoint atualizado em seguida"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="../assets/readme/icone-olho.svg" alt=""/> **Status real de sincronização:** lê o mesmo indicador que aparece no Explorer, via COM do Shell do Windows, em vez de inferir por atributos de arquivo.

<img align="left" width="36" src="../assets/readme/icone-camadas.svg" alt=""/> **Multitarefa configurável:** cada tarefa é um grupo de variáveis no `.env`; adicionar uma nova não exige mexer no código.

<img align="left" width="36" src="../assets/readme/icone-pasta.svg" alt=""/> **Destino resolvido em tempo real:** a pasta parte do usuário atual do Windows e funciona em qualquer perfil, sem reconfiguração.

<img align="left" width="36" src="../assets/readme/icone-trava.svg" alt=""/> **Lock distribuído com heartbeat:** apenas uma máquina processa por vez; se a máquina ativa parar de responder por mais de duas horas, outra assume automaticamente.

<img align="left" width="36" src="../assets/readme/icone-nuvem.svg" alt=""/> **Continuidade sem rede:** o ciclo principal é supervisionado e reiniciado quando necessário; sem acesso à rede, os registros seguem em uma pasta local, e o log principal indica o período de indisponibilidade.

<img align="left" width="36" src="../assets/readme/icone-baixar.svg" alt=""/> **Autoinstalação:** dependências instaladas na primeira execução, com progresso visível na tela.<br><br>

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="../assets/readme/controle-kpi/etapa-a-cada-verificacao.svg" width="412" alt="1. A cada verificação: Percorre as tarefas configuradas; Compara data e tamanho da origem; Aguarda a próxima, se nada mudou"/>
  <img src="../assets/readme/controle-kpi/etapa-ao-detectar-mudanca.svg" width="412" alt="2. Ao detectar mudança: Aguarda um intervalo curto; Copia para a pasta do OneDrive; Confere o tamanho da cópia"/>
  <img src="../assets/readme/controle-kpi/etapa-depois-da-copia.svg" width="412" alt="3. Depois da cópia: Lê o status de sincronização; Usa o mesmo indicador do Explorer; Registra o resultado"/>
  <img src="../assets/readme/controle-kpi/etapa-ao-clicar-em-sincronizar-agora.svg" width="412" alt="4. Ao clicar em Sincronizar agora: Atende ao pedido pela bandeja; Verifica todas as tarefas na hora; Copia o que estiver diferente"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

Antes de começar, você vai precisar ter instalado em sua máquina:

<div align="center">
  <img src="../assets/readme/ferramenta-python-3-10.svg" width="412" alt="Python 3.10+: execução dos robôs"/>
  <img src="../assets/readme/ferramenta-windows.svg" width="412" alt="Windows: ambiente das automações"/>
</div>

<h3 align="center"><samp>✮ Configuração</samp></h3>

<img align="left" width="36" src="../assets/readme/icone-engrenagem.svg" alt=""/> Copie [`env.exemplo`](./Config_Cg/env.exemplo), renomeie para `.env`, mantenha na pasta `Config_Cg` e preencha com os dados reais.<br><br>

<div align="center">
  <img src="../assets/readme/controle-kpi/ajuste-tarefas-n-1-2-3.svg" width="412" alt="Tarefas (N = 1, 2, 3...). TAREFA_N_NOME: nome da tarefa; TAREFA_N_ORIGEM: arquivo de origem; TAREFA_N_DESTINO_SUBPASTA: pasta de destino no OneDrive; TAREFA_N_LINK_SHAREPOINT: biblioteca, se o destino não existir no PC"/>
  <img src="../assets/readme/controle-kpi/ajuste-pasta-e-ritmo.svg" width="412" alt="Pasta e ritmo. PASTA_ONEDRIVE_BASE: pasta raiz do OneDrive no perfil; INTERVALO_CHECK_SEGUNDOS: segundos entre as verificações; SEGUNDOS_ESPERA: espera entre detectar e copiar; MAX_TENTATIVAS: tentativas de cópia"/>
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
