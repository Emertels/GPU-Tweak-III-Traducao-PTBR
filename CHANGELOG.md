# Changelog

Todas as alterações notáveis deste projeto são documentadas neste arquivo.

## [1.1.0] - 2027-01-01

Atualização da tradução para o **ASUS GPU Tweak III v2.2.4.3** e melhorias gerais no instalador gráfico.

### Adicionado
- Tradução das 58 novas chaves da versão `2.2.4.3` do `aseng.xml` (total de `1.142` linhas):
  - Avisos e botões de alteração de hardware/hotplug (`GT3` `IDS="208801..208803"` e `Monitor` `IDS="9027"`, `9029`, `9030`).
  - Títulos em duas linhas da organização do painel inicial (`Home Dashboard Arrange`, `IDS="111201..111286"`), reaproveitando a terminologia existente do `ProgressRing`.
  - Opção `Level Sense` em Configurações Gerais (`IDS="510030"`).
  - Botão `UNDERVOLT` na janela da curva VF (`IDS="243069"`).
- Detecção automática da instalação no `Iniciar-Traducao.bat` usando pastas padrão, processo em execução, Registro do Windows e todas as unidades prontas (`Fixed` / `Removable`).
- Painel de status em tema escuro estilo ASUS/ROG (fundo grafite/obsidiana, apenas o botão principal em vermelho ROG, barra de título escura no Windows 10/11 e layout em duas colunas) exibindo pasta detectada, versão instalada de `GPU Tweak III.exe`, arquivo XML PT-BR localizado (com contagem de linhas), idioma atual e estado do backup `_aseng.xml`.
- Validação de estrutura do arquivo XML de tradução (ignora XMLs não relacionados na mesma pasta) e detecção reforçada do arquivo inglês original com 4 marcadores distintos.
- Mesclagem automática de compatibilidade para futuras versões da ASUS: chaves novas ainda ausentes no XML PT-BR são preservadas em inglês para evitar textos em branco.
- Arquivo `CHANGELOG.md`.

### Melhorado
- Encerramento mais confiável do GPU Tweak III e processos auxiliares (`Monitor`, `GTIII-OSDCtrl`, `ASGT`, `LiveupdateEngine`, `ProfilingEngineEXE`) filtrados pela pasta de instalação, com opção de encerrar instâncias minimizadas na bandeja do sistema.
- Aviso ao detectar o instalador oficial do GPU Tweak III ainda aberto.
- Substituição atômica via arquivo temporário na instalação e na restauração do backup `_aseng.xml`.
- Tratamento silencioso caso a solicitação de administrador (UAC) seja cancelada (`1223`).
- Divisão do payload compactado no `.bat` em blocos menores, mantendo cada linha com folga abaixo do limite de `8.191` caracteres do `cmd.exe` e do limite de `32.767` caracteres de `-EncodedCommand`.
- Renomeação do arquivo de tradução no repositório e no pacote de `aseng.xml` para `PT-BR.xml` (o instalador aplica automaticamente como `aseng.xml`).
- Padronização de “pasta do jogo” para “pasta do programa” no instalador e no `README.md`.
- Atualização da imagem de destaque em `assets/gpu-tweak-iii-pt-br-destaque.jpg` e da captura do instalador em `assets/interface-instalador-pt-br.png`.

### Corrigido
- Erro de digitação em `IDS="60068"` (`" Esolha o perfil que você deseja importar"` → `"Escolha o perfil que você deseja importar"`).
- Concordância de gênero em `IDS="214012"` e `IDS="250019"` (`"do fan externa:"` → `"do fan externo:"`).

## [1.0.0] - 2026-10-07

Primeira versão pública da tradução PT-BR do **ASUS GPU Tweak III** (baseada na versão estável `2.1.9.5`).

### Adicionado
- Tradução completa em português brasileiro baseada no arquivo de idioma da versão `2.1.9.5`, incluindo os avisos e opções de desligamento automático por sobrecorrente.
- Instalador gráfico autônomo `Iniciar-Traducao.bat` com elevação UAC, backup automático em `_aseng.xml`, restauração do idioma inglês e opção de reiniciar o programa ao final.
- Documentação completa no `README.md` com capturas da interface traduzida e do instalador.
