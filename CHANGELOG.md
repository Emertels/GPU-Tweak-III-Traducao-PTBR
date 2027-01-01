# Changelog

Todas as alterações notáveis deste projeto são documentadas neste arquivo.

## [1.1.0] - 2027-01-01

Atualização da tradução para o **ASUS GPU Tweak III v2.2.4.3**, redesenho completo do instalador em tema escuro estilo **ASUS/ROG** e melhorias de confiabilidade.

### Adicionado
- **Tradução das 58 novas chaves** da versão `2.2.4.3` do `aseng.xml` (total de `1.142` linhas):
  - Avisos e botões de alteração de hardware/hotplug (`GT3` `IDS="208801..208803"` e `Monitor` `IDS="9027"`, `9029`, `9030`).
  - Títulos em duas linhas da organização do painel inicial (`Home Dashboard Arrange`, `IDS="111201..111286"`), reaproveitando a terminologia existente do `ProgressRing`.
  - Opção `Level Sense` em Configurações Gerais (`IDS="510030"`).
  - Botão `UNDERVOLT` na janela da curva VF (`IDS="243069"`).
- **Tema escuro completo estilo ASUS/ROG** no instalador gráfico (`Iniciar-Traducao.bat`):
  - Fundo obsidiana (`#0F1015`), cabeçalho preto (`#0A0B0F`) com filete lateral vermelho ROG (`#E6003E`), subtítulo `ASUS • LOCALIZAÇÃO PT-BR` e selo `v1.1.0 PT-BR`.
  - Apenas o botão principal (**INSTALAR TRADUÇÃO PT-BR**) em vermelho ROG; botões secundários (**RESTAURAR INGLÊS ORIGINAL** e **Selecionar pasta…**) em cinza-grafite escuro com bordas sutis, estados de hover/clique e aparência própria quando desabilitados.
  - Barra de título escura nativa no Windows 10/11 via `DwmSetWindowAttribute` (com fallback seguro em sistemas antigos).
  - Cartão de informações em duas colunas (`INSTALAÇÃO`, `VERSÃO APP`, `ARQUIVO PT-BR`, `ESTADO ATUAL`) com filete superior vermelho, borda fina desenhada sem moldura branca padrão do WinForms, ponto indicador colorido de status e rodapé com crédito.
  - Diálogo de reinício ao final (`Sim (S)` / `Não (N)`) redesenhado no mesmo tema escuro, mantendo os atalhos `S`, `N` e `Esc`.
- **Detecção automática real** da instalação (pastas padrão, processo em execução, Registro do Windows e todas as unidades prontas `Fixed` / `Removable`).
- **Validação do XML de tradução** (ignora XMLs não relacionados na mesma pasta) e detecção reforçada do arquivo inglês original com 4 marcadores distintos.
- **Mesclagem automática para versões futuras da ASUS**: chaves novas ainda ausentes no XML PT-BR são preservadas em inglês em vez de ficarem em branco na interface.
- Arquivo `CHANGELOG.md`.

### Melhorado
- Encerramento mais confiável do GPU Tweak III e processos auxiliares (`Monitor`, `GTIII-OSDCtrl`, `ASGT`, `LiveupdateEngine`, `ProfilingEngineEXE`) filtrados pela pasta de instalação, com opção de encerrar instâncias minimizadas na bandeja do sistema.
- Aviso ao detectar o instalador oficial do GPU Tweak III ainda aberto.
- Substituição atômica via arquivo temporário na instalação e na restauração do backup `_aseng.xml`.
- Tratamento silencioso caso a solicitação de administrador (UAC) seja cancelada (`1223`).
- Divisão do payload compactado no `.bat` em blocos seguros (`3` chunks), mantendo cada linha abaixo do limite de `8.191` caracteres do `cmd.exe` e do limite de `32.767` caracteres de `-EncodedCommand`.
- Renomeação do arquivo de tradução no repositório e no pacote de `aseng.xml` para `PT-BR.xml` (o instalador aplica automaticamente como `aseng.xml`).
- Padronização de “pasta do jogo” para “pasta do programa” no instalador e no `README.md`.
- Atualização da imagem de destaque em `assets/gpu-tweak-iii-pt-br-destaque.jpg` e nova captura do instalador em tema escuro em `assets/interface-instalador-pt-br.png` (recortada sem a borda cinza).

### Corrigido
- Elevação UAC no bootstrap do `Iniciar-Traducao.bat`: corrigida a expansão indevida de variáveis `$env:` antes da elevação e adicionado `try/catch` com caixa de erro visível caso algo falhe após o UAC.
- Erro de digitação em `IDS="60068"` (`" Esolha o perfil que você deseja importar"` → `"Escolha o perfil que você deseja importar"`).
- Concordância de gênero em `IDS="214012"` e `IDS="250019"` (`"do fan externa:"` → `"do fan externo:"`).
- Numeração duplicada na lista de instalação pelo script no `README.md` (`5.` → `6.`).

## [1.0.0] - 2026-10-07

Primeira versão pública da tradução PT-BR do **ASUS GPU Tweak III** (baseada na versão estável `2.1.9.5`).

### Adicionado
- Tradução completa em português brasileiro baseada no arquivo de idioma da versão `2.1.9.5`, incluindo os avisos e opções de desligamento automático por sobrecorrente.
- Instalador gráfico autônomo `Iniciar-Traducao.bat` com elevação UAC, backup automático em `_aseng.xml`, restauração do idioma inglês e opção de reiniciar o programa ao final.
- Documentação completa no `README.md` com capturas da interface traduzida e do instalador.
