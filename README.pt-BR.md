<h1 align="center">Mouse Synchronization: Controle várias janelas com um único mouse</h1>

<p align="center"><b>Controle várias janelas ao mesmo tempo com um único mouse - clique, role e arraste em uma janela líder, e todas as outras janelas da lista fazem exatamente o mesmo, no mesmo instante.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <b>Português (BR)</b> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Mouse-Synchronization/releases/latest"><img alt="Baixar para Windows" src="https://img.shields.io/badge/Baixar-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
  <a href="https://duckspace.net/en/mouse-sync/"><img alt="Site" src="https://img.shields.io/badge/Site-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/mouse-sync/"><img alt="Mouse Synchronization - Control many windows with one mouse" src="docs/screenshots/en/cover.webp" width="860"></a></p>

App gratuito para Windows: cada clique, rolagem e arraste em uma janela líder é repetido no mesmo instante nas outras janelas. Organização em grade e atalhos de teclado.

**Guia completo, capturas de tela e vídeos: [duckspace.net/en/mouse-sync](https://duckspace.net/en/mouse-sync/)**

---

## Comece aqui

### Baixar

Baixe a versão mais recente em **[Releases](https://github.com/duckmartians/Mouse-Synchronization/releases/latest)**:

| Seu computador | Download | Observações |
|---|---|---|
| 🪟 **Windows** | [Mouse-Synchronization-setup.exe](https://github.com/duckmartians/Mouse-Synchronization/releases/latest/download/Mouse-Synchronization-setup.exe) | Instalador para Windows 10/11 (64 bits), sem precisar de direitos de administrador. Não há versão para macOS. |

### Instalação

<details open>
<summary><b>🪟 No Windows</b></summary>

1. Abra o arquivo **`Mouse-Synchronization-setup.exe`** baixado.
2. Se aparecer **"O Windows protegeu o computador"** (SmartScreen): clique em **Mais informações** → **Executar assim mesmo**. *(O app é assinado digitalmente pelo editor DUCKMARTIANS. Uma versão recém-lançada ainda pode ser sinalizada até ganhar reputação no SmartScreen - não é vírus.)*
3. Siga o instalador até o fim (instala só para o seu usuário, sem pedir administrador). Se quiser, marque **Create a desktop shortcut**.
4. Abra o app pelo **Menu Iniciar** ou pelo atalho na **Área de Trabalho**. Para remover: **Configurações → Aplicativos → Aplicativos instalados → Mouse Synchronization → Desinstalar**.

</details>

### Primeiros passos

1. **Abra as janelas que você quer controlar** - por exemplo, várias cópias do mesmo programa.
2. **Execute o Mouse Synchronization.** O painel esquerdo, **Janelas abertas**, lista tudo o que está aberto.
3. **Adicione-as à lista de sincronização.** Clique no **➕** verde ao lado de uma janela (ou selecione várias e pressione **Adicionar →**). Elas vão para o painel direito, **Lista de sincronização**. São necessárias **pelo menos 2 janelas**.
4. **Escolha a líder.** Na Lista de sincronização, clique na **estrela ☆** ao lado da janela pela qual você quer controlar. Ela fica **dourada ★** - essa é a sua janela principal.
5. **Pressione Iniciar** (ou **Ctrl + 1**).
6. **Use a janela líder.** Clique, role ou clique e arraste dentro dela, e todas as outras janelas da lista fazem o mesmo no mesmo instante.

Para parar, clique em **Parar sincronização** (ou **Ctrl + 2**). Para uma pausa rápida sem parar, pressione **Pausar** (**Alt + 1**).

---

## Recursos

<img alt="Mouse Synchronization: Mouse Synchronization" src="docs/screenshots/en/running.webp" width="760">

- **Um mouse, várias janelas** - cliques esquerdo, direito e do meio, rolagem e clicar e arrastar dentro da janela líder são enviados ao mesmo tempo para todas as janelas da Lista de sincronização. Só o mouse é sincronizado, não o teclado.
- **Sincronizar pela proporção da janela** - quando as janelas têm tamanhos ou posições diferentes, as ações são casadas pela posição *relativa* em vez de coordenadas exatas.
- **Encontre e adicione janelas rápido** - lista de janelas ao vivo com caixa de busca, **Adicionar correspondentes** para um lote inteiro de uma vez e um filtro pela área de trabalho virtual atual.
- **Organizar em grade** - arruma suas janelas sincronizadas em uma grade uniforme nos monitores que você escolher.
- **Abrir mais janelas** - abre de 1 a 20 cópias extras do programa por trás de uma janela.
- **Atalhos personalizáveis** - Iniciar, Parar e Pausar / Retomar, lembrados entre as sessões.
- **Selo de status flutuante** - verde ao sincronizar, âmbar quando pausado; clique nele para pausar ou retomar.
- **Execute várias cópias da ferramenta** - cada cópia tem seu próprio número e seu próprio atalho de Pausa.
- **9 idiomas** - troque na hora pelo botão 🌐, sem reiniciar.

### 🪟 Painel esquerdo - Janelas abertas

Uma lista ao vivo de todas as janelas abertas no seu computador.
- **➕** - adiciona esta janela à lista de sincronização.
- **👁** - traz esta janela para a frente para você vê-la.
- **Caixa de busca** - digite parte do nome de uma janela para filtrar a lista.
- **Adicionar correspondentes** - adiciona com um clique todas as janelas que correspondem à busca (funciona depois que você digita algo na caixa de busca). Ótimo quando há mais de 10 janelas para adicionar.
- **Apenas a Área de Trabalho atual** - oculta as janelas que estão em outras áreas de trabalho virtuais.

<img alt="Mouse Synchronization: 🪟 Painel esquerdo - Janelas abertas" src="docs/screenshots/en/search.webp" width="760">

### ➕ Abrir mais janelas

Quer mais cópias de um programa? Clique em uma janela na lista **Janelas abertas**, defina o **Nº de janelas** (1-20) e clique em **Abrir mais**. O app encontra o programa por trás daquela janela e abre cópias extras. Alguns programas só permitem uma cópia de si mesmos - eles fecham as extras sozinhos; é uma regra do programa, não um bug.

<img alt="Mouse Synchronization: Abrir mais janelas" src="docs/screenshots/en/more.webp" width="760">

### ↔️ Coluna do meio - ações

- **Adicionar → / ← Remover / Remover tudo** - move janelas para dentro e para fora da lista de sincronização.
- **Atualizar** - procura novamente as janelas abertas (use se uma janela estiver faltando).
- **Organizar** - arruma as janelas sincronizadas em uma grade uniforme nos monitores marcados em **Selecionar monitor**.
- **Selecionar monitor** - marque as telas onde organizar as janelas. A **estrela** indica sua tela "principal"; é apenas um rótulo dentro do app e **não** altera as configurações do Windows.

<img alt="Mouse Synchronization: ↔️ Coluna do meio - ações" src="docs/screenshots/en/arrange.webp" width="760">

### ⭐ Painel direito - Lista de sincronização

As janelas que vão seguir a líder.
- **Estrela ★** - escolhe a janela líder (principal). Apenas uma janela pode ser a líder.
- **👁** - traz essa janela para a frente.
- **➖** - remove esta janela da lista.

Enquanto uma janela está na lista de sincronização, o app acrescenta um pequeno número como `[1]`, `[2]` ao título para você diferenciá-las. Os títulos originais voltam quando você remove a janela ou fecha o app.

<img alt="Mouse Synchronization: ⭐ Painel direito - Lista de sincronização" src="docs/screenshots/en/main.webp" width="760">

### ▶️ Barra inferior - controles

- **Iniciar / Pausar / Parar sincronização** - inicia, pausa ou para a sincronização. As caixinhas abaixo de cada botão são o atalho de teclado dele.
- **Sincronizar pela proporção da janela** - **ative** se suas janelas têm tamanhos ou posições diferentes; deixe **desativado** se todas têm o mesmo tamanho e estão alinhadas.
- **🏠** - abre o site da Duck Martians ([duckmartians.info](https://duckmartians.info)).
- **🌐** - muda o idioma do app (English, Tiếng Việt, বাংলা, हिन्दी, Português (Brasil), Русский, Türkçe, اردو, 简体中文).

<img alt="Mouse Synchronization: Barra inferior - controles" src="docs/screenshots/en/ratio.webp" width="760">

### Selo de status flutuante

Quando a sincronização começa, um pequeno selo aparece no canto da tela: **verde** = sincronizando, **âmbar** = pausado. **Clique no selo** para pausar ou retomar - útil quando outras janelas cobrem o app. Ele some quando você pressiona Parar.

<img alt="Mouse Synchronization: Selo de status flutuante" src="docs/screenshots/en/badge.webp" width="760">

### Executar várias cópias da ferramenta

Você pode abrir o Mouse Synchronization mais de uma vez. Cada cópia recebe seu próprio número ("Instância 1", "Instância 2"…) mostrado no título e no botão Pausar, e seu próprio atalho de Pausa padrão (**Alt + o número dela**), para que você possa pausá-las de forma independente.

<img alt="Mouse Synchronization: Executar várias cópias da ferramenta" src="docs/screenshots/en/copies.webp" width="760">

---

## Grátis

O Mouse Synchronization é **gratuito**: sem conta, sem chave de ativação, sem anúncios. Não precisa de direitos de administrador para janelas normais (veja a seção Solução de problemas abaixo para janelas executadas como administrador).

---

## Requisitos e detalhes

| | |
|---|---|
| **Sistema operacional** | Windows (não há versão para macOS) |
| **Instalação** | Execute `Mouse-Synchronization-setup.exe`; ele instala só para o seu usuário, sem precisar de direitos de administrador |
| **Direitos de administrador** | Não são necessários. Só se uma janela que você quer controlar estiver rodando como administrador é que você também precisa abrir o app com *Executar como administrador*. |
| **Dados salvos** | Idioma e atalhos de teclado em `%APPDATA%\Mouse Synchronization\settings.ini` |
| **Idiomas** | English, Tiếng Việt, বাংলা, हिन्दी, Português (Brasil), Русский, Türkçe, اردو, 简体中文 |
| **Versão** | [Veja a versão mais recente no GitHub](https://github.com/duckmartians/Mouse-Synchronization/releases/latest) |

---

## Atalhos de teclado

| Ação | Atalho padrão |
|---|---|
| Iniciar | **Ctrl + 1** |
| Parar | **Ctrl + 2** |
| Pausar / Retomar | **Alt + 1** |

**Mudar um atalho:** clique em uma caixa de atalho, digite as teclas desejadas (por exemplo `Ctrl` na primeira caixa e `F5` na segunda) e clique fora. As caixas de atalho ficam **bloqueadas durante a sincronização** - pare primeiro para alterá-las. Seus atalhos são lembrados na próxima vez que você abrir o app.

<img alt="Mouse Synchronization: Atalhos de teclado" src="docs/screenshots/en/hotkeys.webp" width="760">

---

## Onde ficam seus dados

| O quê | Onde |
|---|---|
| Idioma e atalhos de teclado | `%APPDATA%\Mouse Synchronization\settings.ini` |

Nada mais é salvo, e o app não envia nada para lugar nenhum - as ações do mouse vão direto para as janelas do seu próprio computador.

---

## Solução de problemas

**Iniciar não faz nada / mostra um aviso** - escolha uma janela principal (estrela dourada ★) e adicione pelo menos 2 janelas à lista de sincronização.

**Uma janela que eu quero não está na lista** - clique em **Atualizar**. Se ela estiver em outra área de trabalho virtual, desmarque **Apenas a Área de Trabalho atual**.

**As outras janelas não reagem quando eu clico** - você precisa agir dentro da janela líder (estrela dourada) enquanto a sincronização está rodando (selo verde). Se uma janela de destino roda "como administrador", o Windows impede que apps normais a controlem - clique com o botão direito no Mouse Synchronization → **Executar como administrador**.

**As janelas não estão alinhadas como eu esperava** - se têm tamanhos diferentes, ative **Sincronizar pela proporção da janela**. Para organizá-las em grade, marque os monitores em **Selecionar monitor** e clique em **Organizar**.

**"Abrir mais" abre uma cópia que fecha na hora** - esse programa só permite uma cópia de si mesmo.

**O Windows bloqueia com "O Windows protegeu o computador"** - clique em **Mais informações → Executar assim mesmo**. O app é assinado digitalmente por DUCKMARTIANS (clique com o botão direito no `.exe` → **Propriedades** → **Assinaturas Digitais** para conferir). Uma versão nova ainda pode ser sinalizada por um tempo - não é vírus.

---

## Perguntas frequentes

**É grátis?**<br>
Sim. Grátis, sem conta nem chave de ativação.

**Nada acontece quando pressiono Iniciar?**<br>
Escolha uma janela líder (estrela dourada ★) e adicione pelo menos 2 janelas à Lista de sincronização.

**Uma janela que eu quero não está na lista?**<br>
Clique em **Atualizar**. Se a janela estiver em outra área de trabalho virtual, desmarque "Apenas a Área de Trabalho atual".

**As outras janelas não reagem quando eu clico?**<br>
Você precisa agir dentro da janela líder enquanto a sincronização está rodando (selo verde). Se uma janela de destino roda como administrador, abra o app com *Executar como administrador*.

**E se minhas janelas tiverem tamanhos diferentes?**<br>
Ative "Sincronizar pela proporção da janela" ou use **Organizar** para arrumá-las em uma grade uniforme.

**Ele sincroniza o teclado?**<br>
Não. Ele só repete as ações do mouse: cliques, rolagem e clicar e arrastar.

**Por que os títulos das janelas mostram [1], [2]?**<br>
O app numera as janelas para você diferenciá-las; os títulos originais voltam quando você remove uma janela da lista ou fecha o app.

**Existe versão para macOS?**<br>
Não, o app só roda no Windows.

---

## Documentação

- [Guia detalhado (em inglês)](docs/GUIDE.md)

---

## Mais ferramentas

- [Cookie Exporter](https://duckspace.net/en/cookie-exporter/)
- [G-Labs Video Downloader](https://duckspace.net/en/video-downloader/)
- [Word Counter &amp; Character Counter](https://duckspace.net/en/word-counter/)
- [Ver todos os apps](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>O Mouse Synchronization é um software independente. Windows é uma marca registrada da Microsoft. Use-o de acordo com os termos dos programas ou jogos que você controla.</sub>
