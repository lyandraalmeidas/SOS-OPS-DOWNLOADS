# SOS Ops

Cadastro operacional para as equipes de **TI, Manutenção, Bebidas, Alimentos e Comércio**, com exportação para Excel.
Funciona **sem internet** em cada aparelho e sincroniza com um **PC servidor** assim que há conexão.

Este repositório serve só para distribuir o instalador. O código-fonte não fica aqui.

**[⬇ Baixar a versão mais recente](../../releases/latest)**: na página que abrir, em **Assets**, baixe o arquivo
`SOS-Ops-Setup-<versão>.exe`.

---

## Como funciona

- **PC servidor (Windows)**: roda o app SOS Ops instalado por este instalador. Ele guarda os dados de todos os setores
  e também entrega o app para os celulares.
- **Celulares e outros PCs**: não instalam nada daqui. Abrem o endereço do PC servidor no navegador e instalam o app
  pela própria página. Cada aparelho grava os lançamentos nele mesmo e envia ao servidor quando tem conexão.
- Os aparelhos se encontram pelo **Tailscale**, uma VPN gratuita que liga o PC e os celulares de qualquer lugar.

## Requisitos

| Aparelho | Precisa de |
|---|---|
| PC servidor | Windows 10 ou 11 (64 bits), ligado durante a operação, com o Tailscale instalado |
| Celulares | Chrome (Android) ou Safari (iPhone), com o Tailscale instalado |

---

## Instalar no PC servidor

1. Baixe o `SOS-Ops-Setup-<versão>.exe` na [página de versões](../../releases/latest) e abra.
2. O Windows pode mostrar **"O Windows protegeu o computador"**, porque o instalador não tem assinatura digital.
   Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Escolha a pasta de instalação (ou mantenha a sugerida) e conclua. O instalador cria atalhos na Área de Trabalho
   e no Menu Iniciar.
4. Abra o SOS Ops. Se o Windows perguntar sobre o firewall, clique em **Permitir** para redes **privadas**.
5. Na tela **Configuração inicial**:
   - crie a conta de **administrador**;
   - marque **Criar contas padrão dos setores** (cada equipe troca o PIN no primeiro acesso);
   - **anote o código de recuperação** (formato `XXXX-XXXX-XXXX`) e guarde em local seguro. Ele é a única forma de
     redefinir o PIN do admin se for esquecido.
6. Deixe o PC pronto para ficar ligado:
   - em Energia, coloque **Suspender = Nunca** (na tomada);
   - **não feche o SOS Ops**: fechar a janela desliga o servidor. Para ele abrir junto com o Windows, coloque um
     atalho do SOS Ops na pasta de inicialização (`Win + R` → `shell:startup`).

## Ligar os celulares

1. Instale o Tailscale no PC servidor e em cada celular e entre na **mesma conta** em todos.
2. **Recomendado: ative o HTTPS.** Sem ele o app funciona, mas o celular não consegue instalá-lo nem abri-lo sem internet.
   - No [painel do Tailscale](https://login.tailscale.com/admin/dns), ative **MagicDNS** e **HTTPS Certificates**.
   - No PC servidor, abra o PowerShell e rode:
     ```powershell
     tailscale serve --bg 4180
     tailscale serve status
     ```
     O segundo comando mostra o endereço do servidor, no formato `https://<nome-do-pc>.<sua-rede>.ts.net`.
3. No PC servidor, em **Configurações > Sincronização > Tokens de sincronização**, crie **um token para cada celular**
   (ex.: "Celular TI 1", tipo **Token de setor**). Se um celular for perdido, basta remover o token dele.
4. No celular, abra o endereço `https://...ts.net`. Na **Configuração inicial**, em **Conectar ao servidor**:
   - **URL do servidor**: o mesmo endereço terminado em `/api`;
   - **Token do dispositivo**: o token criado para este celular;
   - toque em **Conectar e puxar contas/configurações**.
5. Entre com a conta do setor e defina o PIN da equipe.
6. Instale o app no celular:
   - **Android (Chrome)**: menu ⋮ → **Instalar app** ou **Adicionar à tela inicial**;
   - **iPhone (Safari)**: **Compartilhar** → **Adicionar à Tela de Início**.
7. Faça um lançamento de teste: o status no topo deve ficar **Sincronizado** e o lançamento deve aparecer no PC.

---

## Atualizar para uma versão nova

1. No PC servidor, faça um **backup** antes (veja abaixo).
2. Feche o SOS Ops, baixe o instalador da [versão mais recente](../../releases/latest) e instale por cima.
   Não é preciso desinstalar a versão anterior.
3. Os dados são mantidos. Os celulares recebem a versão nova sozinhos na próxima vez que abrirem o app conectados ao servidor.

O SOS Ops não avisa quando sai uma versão nova. Para ser avisado, clique em **Watch → Custom → Releases** no topo
desta página.

## Backup

No PC servidor, com a conta admin: **Configurações > Backup local (criptografado)** → defina uma senha →
**Exportar backup**.

- Guarde o arquivo **fora do PC** (pendrive ou nuvem) e a senha em outro lugar. Sem a senha, o backup não abre.
- Para restaurar, use **Importar backup** na mesma tela.
- Os dados do servidor ficam em `%APPDATA%\Parque Ops\`. Copiar essa pasta também serve como cópia extra.

## Desinstalar

Use **Configurações do Windows > Aplicativos > SOS Ops > Desinstalar**. Os dados em `%APPDATA%\Parque Ops\`
**não são apagados**; se for reinstalar, eles voltam. Para remover tudo, apague essa pasta depois de desinstalar.

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| "Servidor não encontrado" ou "Não foi possível conectar ao servidor" | Confira se o Tailscale está ligado no celular e no PC, e se o PC está ligado, sem suspensão e com o SOS Ops aberto. |
| "Sem permissão para sincronizar" | O token está errado ou foi removido. Crie outro no PC e informe em Configurações > Sincronização. |
| O celular não oferece "Instalar app" | Abra pelo endereço `https://...ts.net`, não pelo `http://` com IP. |
| Aviso amarelo de sincronização atrasada | Há lançamentos sem enviar há mais de 1 dia. Confira o Tailscale e o PC servidor e toque em **Sincronizar agora**. |
| Equipe esqueceu o PIN | O admin redefine em **Configurações > Contas e setores** (botão **PIN** na conta). |
| Admin esqueceu o PIN | Na tela de login do PC servidor, use **Esqueci o PIN do admin** e o código de recuperação. |

## Suporte

Encontrou um problema? Abra uma **issue** neste repositório informando a versão do SOS Ops, o aparelho e o que
aconteceu (um print da tela ajuda muito).
