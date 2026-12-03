# Home Server + Tailscale — Contexto do Projeto

## 🔄 Estado atual (verificado a 2026-10-10; HDD atualizado a 2026-10-11; logind/journal e Wi-Fi a 2026-10-12; Tailscale a 2026-10-13; Acer a 2026-10-14; SSH e firewall a 2026-10-15; âmbito a 2026-10-18; atualizações e /boot a 2026-10-31; testes sem o HDD1TB e TraderScope a 2026-11-23)

> Prevalece sobre o texto histórico abaixo, quando houver diferença.
>
> - **Atualizações de segurança automáticas (decisão do Ivan, 2026-10-31).** Motivo: não havia nada que instalasse atualizações (só o `dnf-makecache.timer` e o aviso do Cockpit); o aviso de 25/10 ficou 6 dias por tratar e havia ~200 pacotes de segurança em atraso desde agosto, incluindo kernel, OpenSSH, sudo e glibc. **`dnf-automatic`** (`dnf-automatic.timer`, diário ~06:00) aplica **só segurança** (`upgrade_type = security`), **nunca reinicia** (`reboot = never`); as restantes ficam à espera da confirmação do Ivan: `dnf-aviso-mensal.timer` (dia 1, 11:00) avisa com link para o Cockpit, onde ele revê e instala. Depois de cada execução, **`/usr/local/sbin/dnf-verifica`** (`ExecStartPost=` no drop-in `dnf-automatic.service.d/10-verifica.conf`) confirma vmlinuz + initramfs legível para cada kernel, nenhum `.tmp` no `/boot` e ≥200 MB livres; se falhar, a unit fica `failed` e o `OnFailure=` global (tarefa 21) alerta; se for preciso reiniciar, manda "Reinício necessário" (p3, 1 vez por dia). Check próprio no healthchecks.io, `homeserver-dnf` (1 dia + 6 h), `HC_DNF_PING_URL` em `/etc/alerta.conf`. Cópias em [infra/scripts/](infra/scripts/). **Porquê a verificação própria:** no `dnf upgrade --security` manual de 2026-10-31 o `/boot` (960 MB) encheu e o dracut não criou os initramfs, mas o `dnf` terminou com `Complete!`. **Kernels: `installonly_limit=2`** (era 3; decisão de 2026-10-31): com 3 kernels de ~230 MB (initramfs de 159 MB + kdump) mais a imagem rescue, o `/boot` não tem espaço para o initramfs temporário. Kernel de instalação 6.12.0-55.9.1 removido; ficam o atual e o anterior, mais o rescue.
> - **Convenção de nomes (decisão do Ivan, 2026-10-13; substitui `homelan`/`hometail` de 2026-09-28):** o mesmo nome nos dois caminhos e o sufixo diz qual se usa. **`<nome>.local` = LAN** (mDNS) e **`<nome>` sem sufixo = tailnet** (MagicDNS; FQDN completo omitido porque o repositório é público). Nomes: `homeserver` (servidor), `asus` (ZenBook, Omarchy) e `acer` (Acer Predator, Windows 11; era `DAT-WS-IA-01`. **Decidido a 2026-10-13, feito a 2026-10-14:** o nome do computador Windows também passou a `acer`, para o `acer.local` funcionar na LAN; o nome `DAT-WS-IA-01` deixou de ser usado na rede). Telemóvel e tablet mantêm os nomes. **Alternativa recusada:** sufixos `.lan`/`.tail`. O Tailscale não aceita pontos no nome do nó, e o `.lan` exigiria um DNS local (`dnsmasq` + split DNS) com o servidor como ponto único de falha. **Avahi:** `deny-interfaces=tailscale0` no servidor e no Asus, porque sem isto o nome `.local` era anunciado também com o IP `100.x`. **SSH no Asus:** o alias `homeserver` do `~/.ssh/config` já não força a LAN (`HostKeyAlias homeserver` comum a todos os nomes). Validado a 2026-10-13: `ssh homeserver` (tailnet), `ssh homeserver.local` (LAN) e `asus.local` → `192.168.1.110` visto do servidor.
> - **Tailnet migrada para a conta pessoal (decisão do Ivan, 2026-10-13).** A conta `digitalltogether.com` ficou bloqueada ("Trial ended": sem aprovar nem adicionar dispositivos). **Motivo:** a Tailscale trata um domínio próprio como uso empresarial; o homelab é pessoal, e o plano **Personal** (gratuito, só para uso não comercial) exige isso mesmo. Passou a usar a conta Google pessoal do Ivan (Gmail; endereço omitido porque o repositório é público). Alternativas recusadas: passar a tailnet da DAT para o Personal (ambíguo face aos termos, por ser um domínio da empresa), pagar o plano Starter (sem necessidade) e Headscale (obrigaria a expor o servidor; fica como possível estudo futuro). **Efeitos:** IPs `100.x` e sufixo MagicDNS novos; os nomes dos nós mantêm-se. Nós na tailnet nova: `homeserver`, `asus`, `tab-s8-de-ivan`, `redmi-note-14` (todos testados a 2026-10-13) e `acer` (2026-10-14: `tailscale ping acer` direto pela LAN, `acer.local` → `192.168.1.100`); `homeserver` com expiração da chave desativada. Nós da tailnet antiga apagados pelo Ivan a 2026-10-14: a migração está concluída.
> - **ZenBook Duo UX482:** desde outubro de 2026 corre **Omarchy (Arch Linux + Hyprland)** e já não Windows 11 Home. Tailscale instalado e na tailnet nova desde 2026-10-13. Hostname `asus` (era `omarchy`), nó `asus` (`100.99.98.113`).
> - **Avahi/mDNS:** ativo; `homeserver.local` resolve na LAN (até 2026-10-13 era `homelan.local`). O serviço `mdns` foi aberto no firewalld a 2026-09-28.
> - **Chave GPG do repositório Tailscale:** importada (`gpg-pubkey` presente). O `sudo dnf makecache` de 2026-10-12 passou sem erros nos 3 repos (BaseOS, AppStream, Tailscale); o erro de 2026-10-11 era só por correr sem `sudo`.
> - **Wi-Fi do servidor (`wlp3s0`): recurso abandonado (decisão do Ivan a 2026-10-12).** Substitui a decisão de 2026-08-07. Investigado a 2026-10-12: o Wi-Fi estava em baixo desde 2026-09-01 00:18 **sem ser intencional** (o NetworkManager esgotou as 4 tentativas de religação; a causa exata perdeu-se porque o journal era volátil). **Motivo:** o recurso só cobria falhas do cabo ou da porta Ethernet (usa o mesmo router), esteve morto 6 semanas sem ninguém dar por isso, e o acesso alternativo já está garantido pelo Tailscale e pelo mDNS. **Ficou reativável:** o perfil `Vodafone-C27A91 2.4G` mantém-se com a password guardada, só com `connection.autoconnect no`; o rádio continua ligado. Para reativar: `sudo nmcli connection modify "Vodafone-C27A91 2.4G" connection.autoconnect yes connection.autoconnect-retries 0 && sudo nmcli connection up "Vodafone-C27A91 2.4G"` (o `autoconnect-retries 0` evita repetir a falha de setembro) e criar a reserva DHCP para o MAC `80:a5:89:93:a6:fb`.
> - **Loop de suspensão do `systemd-logind` corrigido a 2026-10-12.** O `/etc/systemd/logind.conf` criado em agosto não tinha `[Login]`, por isso a tampa fechada pedia `suspend` sem parar e o `suspend.target` mascarado recusava. Durante 66 dias o `logind` gastou ~82% de um core, gerou ~1,8 GB/semana de `/var/log/messages` e deixou o journal com só ~6 min de histórico. Corrigido com o drop-in `/etc/systemd/logind.conf.d/10-homeserver.conf` (o ficheiro antigo ficou como `logind.conf.bak-2026-10-12`); a máscara dos alvos de suspensão mantém-se. **Journal agora persistente** (`/etc/systemd/journald.conf.d/10-persistent.conf`, `SystemMaxUse=1G`). Os `/var/log/messages-2026*` antigos (~7 GB de lixo do loop) ficam a cargo do `logrotate` (decisão do Ivan a 2026-10-12: não apagar à mão; o último sai por volta de 2026-11-08). Ver [infra/docs/09-logind-journald.md](infra/docs/09-logind-journald.md).
> - **HDD externo 5 TB** (`/dev/sdb1`, XFS): **montado em `/mnt/dados` pelo `/etc/fstab`** (UUID + `nofail`) desde 2026-10-11. Regra `udev` do `hdparm` recriada (APM 254 confirmado). Pastas: só `backups/` (o Ivan apagou `filecloud/` e `arquivo/`, que estavam vazias, a 2026-10-11; confirmado a 2026-10-12 que não fazem falta: a `filecloud/` deixou de ter uso com a saída do FileCloud do plano a 2026-10-18 e a `arquivo/` ficou redundante com `backups/Ivan_SSD/Arquivo`). SMART saudável a 2026-10-11 (0 setores realocados/pendentes, teste curto sem erros); teste longo em curso a 2026-10-12; vigiado pelo `smartd` desde 2026-10-12. Ver [infra/docs/04-storage-hdd-5tb.md](infra/docs/04-storage-hdd-5tb.md).
> - **HDD1TB = disco de backups do servidor (decisão do Ivan, 2026-11-12).** HDD USB de 1 TB (2,5", Samsung/Seagate HN-M101MBB), `ext4` com etiqueta `HDD1TB`, montado em **`/mnt/hdd1tb`** pelo `/etc/fstab` (UUID + `nofail,x-systemd.device-timeout=10s`) desde 2026-11-12. Antes de entrar ao serviço: `badblocks -wsv` completo sem blocos maus (2026-11-10) e SMART limpo (0 pendentes, 0 realocados). **Motivo:** o WD de 5 TB começou a ter setores ilegíveis a 2026-11-07 (30 pendentes, estáveis; teste longo SMART falhado a 2026-11-09) e passa a guardar **só media** (sem RMA). **O que está no HDD1TB:** `05_Backups/traderscope/` (restic + `ultima/` da BD da TraderScope, desde 2026-11-12, mudado na sessão do projeto 002) e `05_Backups/restic-asus/` (repositório do `rest-server` com o restic do asus, mudado a 2026-11-12: `rsync -aHAX`, 18,85 GB, 1156 = 1156 ficheiros, backup de teste OK); na raiz, uma cópia do arquivo pessoal do SSD externo. A unidade `rest-server` usa `--path`, `RequiresMountsFor` e `ReadWritePaths` em `/mnt/hdd1tb/05_Backups/restic-asus` (se o disco não montar, o serviço não arranca e não escreve no SSD do sistema). **Feito 2026-11-14:** cópias antigas no WD (`/mnt/dados/backups/restic` e `traderscope.antigo-20261112`) apagadas com OK do Ivan, depois de backups automáticos bons no HDD1TB (doc 12). **Risco aceite:** o HDD1TB passa a ser a única cópia local dos backups; a segunda perna é a cópia fora de casa (Drive, fase 3 do backup da TraderScope, por fazer). Scripts do restic/rest-server: repositório `omarchy-config`, pasta `backup/`. **Testes de 2026-11-23 (tarefa 48):** reinício e arranque sem o disco OK (sem emergency mode, TraderScope ativa, o `rest-server` fica parado e chega o alerta, porque o `OnFailure=` também dispara em falhas por dependência); um disco religado a quente **não monta sozinho** (`sudo systemctl start mnt-hdd1tb.mount rest-server.service`). Correções aprovadas pelo Ivan no mesmo dia: o `rest-server` espera até 30 s pelo IP da tailnet (`ExecStartPre`; acabou o falso alarme em cada arranque) e o `alerta-verifica` avisa se o `/mnt/hdd1tb` ficar 5 min sem montagem. Kernel atual: 6.12.0-264.19.1.el10_3. Ver [infra/docs/12-hdd1tb-disco-backups.md](infra/docs/12-hdd1tb-disco-backups.md).
> - **Backup do arquivo pessoal (decisão do Ivan, 2026-10-11):** este disco guarda a cópia local do `Arquivo` do SSD externo de 1 TB (`Ivan_SSD`) em `/mnt/dados/backups/Ivan_SSD/`. Motivo: o SSD era a única cópia local das fotos; o OneDrive é a cópia fora de casa. Alternativas recusadas: ligar o SSD diretamente ao servidor (o RHEL não traz suporte NTFS) e um disco novo (este tem 4,5 TB livres e SMART saudável).
> - **TraderScope de volta ao servidor em 24/7 (verificado a 2026-11-23):** `traderscope.service` enabled e ativo, com a unit criada a 2026-11-07 nas sessões do projeto 002 (o detalhe e as decisões estão no `PLANO.md` desse repositório). A BD fica no SSD (`/opt/traderscope`), com backup às 04:00 para o HDD1TB. O ponto seguinte é histórico.
> - **TraderScope removida do servidor a 2026-10-12** (decisão do Ivan): serviço, `/opt/traderscope`, porta `8765/tcp` no firewalld, `tailscale serve`, operador do Tailscale (`ivan`) e deploy key. A app passa a ser desenvolvida só localmente (Acer + ZenBook) e volta ao servidor 24/7 quando estiver sólida. Ver `PLANO.md` (M7) no repositório `002-26-traderscope`. Nota: sem operador, os comandos `tailscale serve`/`set` voltam a precisar de `sudo`.
> - **Âmbito reduzido ao TraderScope (decisão do Ivan, 2026-10-18).** O único projeto planeado para o servidor passa a ser o **regresso do TraderScope em 24/7**, quando a app estiver sólida localmente (tarefa 13(e); antes disso, autenticação no `live_server`, que estava aberto à LAN). **Saem do plano, com tudo o que deles dependia:** FileCloud (e a decisão Docker vs Podman, que só existia por causa dele), sub-projeto Web Server + Cloudflare Tunnel (incluindo a passagem do DNS do `digitalltogether.xyz` para a Cloudflare), sub-projeto Guacamole, xrdp (tablet Android) e TraderShark. Nada disto chegou a ser instalado no servidor (verificado a 2026-10-18: `xrdp` e `docker-ce` ausentes, `/mnt/dados` só com `backups/`). Foram apagados `services/filecloud/`, `services/tradershark/`, `services/web-server/` e `infra/docs/07-acesso-grafico-xrdp.md` (ficam no histórico do git). O Podman continua instalado por vir com o RHEL; serve para a prática de contentores do RHCSA. **Por reavaliar:** a instalação "Server with GUI" foi escolhida por causa do TraderShark; o GNOME fica por agora (o X11 forwarding usa as apps gráficas do servidor).
> - **Media center: 1.º serviço = Navidrome, instalado a 2026-11-23 (decisão do Ivan; a condição de 2026-10-21, MVP da TraderScope, cumpriu-se a 2026-11-22).** Podman **sem root + Quadlet** com a imagem oficial `deluan/navidrome:0.64.2` (versão fixada, atualização à mão), utilizador próprio **`navidrome`** (UID 1002, `nologin`, linger). **Motivo da forma:** a imagem traz o `ffmpeg` (transcodificação para Opus, poupa dados móveis), que os repositórios do RHEL não têm; o RPM oficial ficaria sem ele (rejeitado, tal como juntar o EPEL só por isto). Música **só de leitura** do espelho `/mnt/dados/media/Music` (SELinux `container_ro_file_t` por `semanage fcontext`). Acesso **só pela tailnet**: escuta em `127.0.0.1:4533`, publicado por `tailscale serve --bg --https=4533` em `https://homeserver.taildc92c5.ts.net:4533`; nada aberto na firewall nem na LAN. Telemetria desligada. **Espelho da música passou a `--delete`** (aprovado pelo Ivan a 2026-11-23; Videos/Pictures continuam sem): o que é apagado vai para `.substituidos/<data>/Music` (90 dias). Cliente: Symfonium no Redmi Note 14 (Tailscale ligada só quando precisa). Jellyfin/Plex rejeitados (mais pesados / proprietário). **Risco aceite:** a música está no WD com setores pendentes; plano B = HDD1TB (decisão do Ivan). **Achado:** o `podman` 6.1.4 (dnf-automatic, 2026-11-20) com o `containers-common` 5.8 parte o Podman sem root para **todos** os utilizadores (tenta `/var/lib/containers/storage`); corrigido só no `navidrome` com `~/.config/containers/storage.conf`; solução geral por decidir. Ver [media/docs/01-navidrome.md](media/docs/01-navidrome.md). Pendentes: transcodificação em dados móveis, teste de reinício, 13 álbuns sem capa, alerta ntfy e backup de `/home/navidrome/data`.
> - **SSH: só por chave desde 2026-10-15** (decisão do Ivan). Três chaves ED25519 no `authorized_keys`, com o comentário a dizer o dispositivo: `ivan@acer`, `ivan@asus` e `ivan@redmi-note-14` (Termius, gerada na app e enviada com "Export to host"; testada por Wi-Fi e só com dados móveis). **2026-10-18:** quarta chave, `ivan@acer-kali` (WSL Kali Linux do acer, que substituiu o Ubuntu), para o X11 forwarding pelo WSLg. **2026-10-21:** quinta chave, `ivan@tab-s8-de-ivan` (tablet, Termius), acrescentada à mão a partir do Asus porque, sem password, o "Export to host" do Termius já não funciona; testada fora de casa (hotspot do telemóvel, dados móveis). Os comentários antigos `ivan@DAT-WS-IA-01` e `ivan@zenbook` foram renomeados no mesmo dia (as chaves ficaram iguais). A password foi desligada com o drop-in `/etc/ssh/sshd_config.d/10-sem-password.conf` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`); o `sshd -T` confirma os dois a `no` e, a partir do Asus, um login forçado por password é recusado pela LAN e pela tailnet. Nos portáteis não há SSH de entrada (decisão de 2026-10-14). **Incoerência corrigida a 2026-10-15:** o OpenSSH Server do `acer` estava `Running`/`Automatic`; foi parado, passou a `Disabled` e a regra `OpenSSH-Server-In-TCP` da firewall do Windows foi desligada (desativado, não desinstalado: volta com `Set-Service sshd -StartupType Automatic; Start-Service sshd` e `Enable-NetFirewallRule`). A porta 22 do `acer` não responde, vista do Asus por `acer` e `acer.local`. No Asus (Omarchy), o `sshd` está inativo e desativado, sem nada à escuta na porta 22 (confirmado a 2026-10-15). Ver [infra/docs/03-ssh.md](infra/docs/03-ssh.md).
> - **Firewall: Cockpit e SSH só a partir da LAN e da tailnet (2026-10-15).** **Motivo:** o servidor tem um endereço **IPv6 global** em `enp2s0` (prefixo do ISP, omitido porque o repositório é público). Em IPv6 não há NAT, e os serviços `cockpit` e `ssh` estavam abertos a qualquer origem na zona `public`, o que deixava a proteção só a cargo da firewall do router. O Cockpit era o único acesso que ainda aceitava password. **Agora:** os serviços `cockpit` e `ssh` saíram da zona `public` e entram só por *rich rules* de origem: `192.168.1.0/24` (LAN), `100.64.0.0/10` (tailnet IPv4) e `fd7a:115c:a1e0::/48` (tailnet IPv6). O IPv6 global da LAN fica recusado de propósito, porque o prefixo do ISP pode mudar; o `homeserver.local` também resolve para esse endereço, mas a recusa é imediata e os clientes voltam ao IPv4. **Validado a partir do Asus:** Cockpit e SSH funcionam por `homeserver.local`, `192.168.1.2`, `homeserver` e pelos IPs da tailnet (v4 e v6); pelo IPv6 global são recusados. A `tailscale0` não tem zona atribuída (aplica-se a `public`, a zona por omissão). Por testar (opcional): se o router bloqueia IPv6 vindo da Internet (telemóvel só com dados móveis, sem Tailscale).
> - **Alertas para o telemóvel desde 2026-10-20 (tarefa 21).** ntfy.sh (tópico secreto em `/etc/alerta.conf`) para smartd, serviços falhados (`OnFailure=` global), disco a 85% e falta de corrente; healthchecks.io (ping a cada 5 min) para o servidor em baixo. O "Não incomodar" do telemóvel é sempre respeitado (decisão do Ivan). **Desde 2026-11-27 o smartd só avisa quando há novidade** (aviso novo ou valor diferente; estado em `/var/lib/alerta-smartd`). Ver [infra/docs/10-alertas-ntfy-healthchecks.md](infra/docs/10-alertas-ntfy-healthchecks.md).
> - **Repositório público** (decisão do Ivan a 2026-10-08).
> - **Memória do Claude:** sincronizada entre o Omarchy e o Windows pelo repositório privado `claude-memoria` (concluído a 2026-10-10).

## ⚠️ Migração em curso: Rocky Linux → RHEL Developer

> **Nota de 2026-10-18:** o texto desta secção é histórico. O TraderShark, o FileCloud e o xrdp nela referidos saíram do plano (ver "Âmbito reduzido ao TraderScope" no Estado atual).

> **Decisão tomada em 2026-08-05.** O servidor vai ser **recriado do zero** com **RHEL (Red Hat Developer Subscription for Individuals)**, substituindo o Rocky Linux 10 atualmente instalado. Motivo principal: usar o SO oficial da certificação **RHCSA** para estudo/prática, e não um rebuild binário. Aproveita-se também para instalar o **TraderShark** (app nativa de trading desportivo, sensível a latência).
>
> **Mudança adicional (mesma data):** o **Jellyfin e o Navidrome saem do projeto** — o serviço principal do servidor passa a ser o **FileCloud** (partilha/sincronização de ficheiros), que consolida aqui o que estava planeado como projeto separado ("FileCloud na AWS"). A estrutura de pastas do HDD 5TB é reorganizada de acordo (deixa de ser filmes/séries/música).
>
> **Reinstalação em curso — rede e SSH operacionais, X11 em configuração (2026-08-09).** ISO DVD x86_64 verificada por checksum, pen USB criada com Rufus (modo DD Image), instalação "Server with GUI" concluída no ASUS X555L, subscrição registada via `subscription-manager register` (sem `--auto-attach` — ver [infra/docs/05-subscription-manager.md](infra/docs/05-subscription-manager.md)), `dnf update -y` aplicado (versão atual: RHEL 10.2 "Coughlan"). SSH ativo e acessível, modo headless configurado (passos 1–2), Tailscale reinstalado e autenticado como novo node `homeserver` (IP `100.98.31.9`, MagicDNS testado com sucesso). Servidor já colocado na rack definitiva, ligado por Ethernet + Wi-Fi (Wi-Fi mantido propositadamente como via de acesso permanente de recurso, decisão do Ivan). **Os dois bugs de rede/SSH foram resolvidos em 2026-08-09:** IP estático `192.168.1.2` a aplicar-se corretamente em `enp2s0` (o perfil `nmcli` ativo estava trocado — corrigido), autenticação SSH por chave a funcionar de forma consistente (causa real: `~/.ssh` nem existia no servidor — recriado com permissões e contexto SELinux corretos). Confirmado também que `subscription-manager status` mostrar `Registered` (não `Current`) é o comportamento esperado em Simple Content Access, não um problema. **TraderShark continua pausado** (decisão do Ivan em 2026-08-07 — problemas na própria aplicação, projeto secundário), mas **o X11 forwarding foi retomado por decisão do Ivan em 2026-08-09**, independente do TraderShark — em configuração, ver checklist. xrdp mantém-se pausado (caso de uso futuro independente, tablet Android). **Decisões que não dependem do SO** (armazenamento HDD 5TB, conta Tailscale `digitalltogether.com`, IPs/DHCP reservations, topologia de rede) **mantêm-se inalteradas**.
>
> **Vai mudar:**
> - SO: Rocky Linux 10 → RHEL 10 Developer Subscription, instalação "Server with GUI" (GNOME) — deixa de ser Minimal, porque o TraderShark precisa de sessão gráfica local
> - Identidade Tailscale do servidor (novo node — remover o node `homeserver` antigo no admin console após a reinstalação)
> - Chave de host SSH (nova — clientes vão pedir para aceitar a fingerprint nova)
> - Modo headless deixa de ser "sempre" — passa a "headless por padrão, exceto durante o uso do TraderShark" (sessão local, tampa aberta)
>
> **Não muda:**
> - Hardware (ASUS X555L)
> - HDD externo 5TB WD My Passport, estrutura `/mnt/dados`, `hdparm`
> - Conta Tailscale `digitalltogether.com`, plano Free *(mudou a 2026-10-13 — ver Estado atual)*
> - IPs LAN, reservas DHCP, topologia de rede
> - Política de SSH por chave (sem password)

---

## Objetivo

Transformar um portátil antigo (ASUS X555L) num home server headless a correr **RHEL (Red Hat Developer Subscription for Individuals)**, acessível remotamente via Tailscale. Além do papel de servidor doméstico, o projeto serve estes objetivos (âmbito revisto a 2026-10-18):

- **Estudo e prática para a certificação RHCSA** (Red Hat Certified System Administrator) — maioritariamente via CLI (utilizadores/grupos, permissões, LVM/storage, systemd, firewalld, SELinux, containers com Podman)
- **TraderScope em 24/7** — único serviço; de volta ao servidor desde 2026-11-07 (repositório `002-26-traderscope`, `PLANO.md` M7)
- **Backup local do arquivo pessoal** no HDD externo 5TB (`/mnt/dados/backups`)
- Acesso gráfico pontual por X11 forwarding (Omarchy e WSL do acer)

---

## Hardware do Servidor

| Componente | Especificação |
|---|---|
| Modelo | ASUS X555L |
| CPU | Intel Core i7 (4ª ou 5ª geração) |
| RAM | 8 GB DDR3 |
| Disco interno | SSD (SO + serviços) |
| Disco externo | HDD 5TB WD My Passport (backups — uso 24/7 aceitável para home server de uso familiar) |
| Rede | Ethernet ao router doméstico |
| Avaria | Placa de som — irrelevante para servidor |

---

## Stack Técnico

| Camada | Tecnologia |
|---|---|
| SO | **RHEL 10** (Red Hat Developer Subscription for Individuals), instalação "Server with GUI" (GNOME) — versão confirmada em 2026-08-05 como a base atual do exame RHCSA |
| Subscrição | `subscription-manager register` — conta gratuita developers.redhat.com, uso de desenvolvimento individual (não produção em equipa) |
| VPN mesh | Tailscale — conta Google pessoal do Ivan (Gmail), plano **Personal** gratuito — migrada a 2026-10-13 a partir da conta `digitalltogether.com` (ver Estado atual). Antes: conta `digitalltogether.com`, plano Free (decisão de 2026-08-03, revertida a 2026-10-13) |
| Contentores | Podman (vem com o RHEL; só prática RHCSA, nenhum serviço em contentor) |
| Serviço | TraderScope (24/7, de volta ao servidor desde 2026-11-07) |
| Acesso remoto Linux (terminal) | SSH |
| Acesso remoto Linux (gráfico) | X11 forwarding (`ssh -Y` a partir do Omarchy; `ssh -X` a partir do WSL do acer, via WSLg) |
| Gestão de pacotes | `dnf` (não `apt`) |

---

## Topologia de Rede

### Dispositivos na Tailnet

| Dispositivo | OS | Protocolo de acesso |
|---|---|---|
| ASUS X555L (servidor) | RHEL (Developer Subscription) | SSH, X11 forwarding |
| Acer Predator — `acer` (workstation Ivan; era DAT-WS-IA-01) | Windows 11 Pro | RDP / SSH |
| ZenBook Duo UX482 | Omarchy (Arch Linux + Hyprland), desde 10/2026 (antes: Windows 11 Home) | SSH |
| Telemóvel (pessoal, Xiaomi Redmi Note 14) | Android | App Tailscale |
| Tablet (pessoal, Samsung Galaxy Tab S8) | Android | App Tailscale + Termius (acesso fora de casa testado a 2026-10-21) |

> PC Kyndryl e Telemóvel Kyndryl excluídos do projeto — equipamentos corporativos, risco de violação de políticas de segurança da Kyndryl.

### IPs e Hostnames

| Dispositivo | IP LAN | IP Tailscale |
|---|---|---|
| Servidor — homeserver (ASUS X555L) | `192.168.1.2` (estático, Ethernet `enp2s0`, reconfirmado a 2026-10-10) · Wi-Fi `wlp3s0` em baixo desde 2026-09-01, recurso abandonado a 2026-10-12, reativável (antes `192.168.1.146`, dinâmico) | `100.112.247.104` (tailnet pessoal, desde 2026-10-13; antes `100.98.31.9`) |
| acer (Acer Predator) — Wi-Fi | `192.168.1.100` | `100.82.47.47` (tailnet pessoal, desde 2026-10-14; antes `100.124.224.123`) |
| acer (Acer Predator) — Ethernet | `192.168.1.101` | `100.82.47.47` |
| ZenBook UX482 — Wi-Fi | `192.168.1.110` | `100.99.98.113` |
| ZenBook UX482 — Ethernet USB-C | `192.168.1.111` | `100.99.98.113` |
| Telemóvel (pessoal, Redmi Note 14) | — | `100.108.10.121` |
| Tablet (pessoal, Galaxy Tab S8) | — | `100.119.33.58` |
| Smart TV (Xiaomi) | `192.168.1.120` | — (sem Tailscale) |

> Pool DHCP do router (Vodafone): `192.168.1.64–253`. Reservas DHCP dentro deste range. Homeserver com IP estático via `nmcli` fora do pool. **Decisão do Ivan (reconfirmada a 2026-10-12):** o servidor fica com IP estático no SO, de propósito; é a exceção à regra de reservas DHCP, que continua a valer para os outros dispositivos. Vantagem técnica (nota do Kody, não é motivo dado pelo Ivan): o IP não depende da configuração do router.

### Acesso à tailnet

- Conta Tailscale: conta Google pessoal do Ivan (Gmail), plano Personal — desde 2026-10-13 (antes `ivan.almeida@digitalltogether.com`)
- Painel admin: `https://login.tailscale.com/admin/machines`
- **MagicDNS ativo** — resolução por hostname dentro da tailnet, funciona em qualquer rede (Wi-Fi, dados móveis), sem precisar do IP Tailscale. Confirmado com `ssh ivan@homeserver` a partir do telemóvel via dados móveis (nome da altura; voltou a ser `ssh ivan@homeserver` a 2026-10-13).

### Nomes DNS dos nodes (MagicDNS)

| Dispositivo | Hostname MagicDNS |
|---|---|
| Servidor (ASUS X555L) | `homeserver` (foi `hometail` de 2026-09-28 a 2026-10-13) |
| Acer Predator | `acer` (era `dat-ws-ia-01` até 2026-10-14) |
| ZenBook UX482 | `asus` (era `ux482` até 2026-10-13) |
| Telemóvel (Redmi Note 14) | `redmi-note-14` |
| Tablet (Galaxy Tab S8) | `tab-s8-de-ivan` |

> Nomes revistos a 2026-10-13 (ver "Convenção de nomes" no Estado atual). O `dat-ws-ia-01` passou a `acer` a 2026-10-14.

---

## Estrutura de Armazenamento

```
SSD interno
├── RHEL (Developer Subscription)
├── Serviços (Tailscale, TraderScope)
└── Configurações e logs

HDD externo 5TB WD My Passport (ponto de montagem: /mnt/dados) — SÓ MEDIA desde 2026-11-12 (setores ilegíveis)
├── /mnt/dados/media     (espelho legível de Music/Videos/Pictures do asus, tarefa 29(b))
└── /mnt/dados/backups   (só Ivan_SSD; cópias antigas do restic e da TraderScope apagadas a 2026-11-14)
    └── Ivan_SSD/Arquivo   (cópia do arquivo pessoal do SSD externo, 2026-10-11 — ver infra/docs/08-backup-arquivo-ssd.md)

HDD USB 1TB "HDD1TB" (ext4, ponto de montagem: /mnt/hdd1tb) — DISCO DE BACKUPS desde 2026-11-12
├── 05_Backups/restic-asus   (rest-server: restic do asus, append-only)
├── 05_Backups/traderscope   (restic + última cópia da BD da TraderScope, 04:00)
└── 01_…99_                  (cópia do arquivo pessoal do SSD externo)
```

> **Nota de armazenamento:** SSD M.2 2280 1TB (enclosure USB) usado como disco portátil de alta capacidade para transferência de ficheiros entre máquinas — não integrado no servidor. HDD 5TB WD My Passport escolhido pelo espaço; spin-down pode ser desativado via `hdparm` se causar delays de acesso.
>
> ⚠️ **Reestruturação de 2026-08-05:** as pastas `filmes`/`series`/`musica` (pensadas para Jellyfin/Navidrome) saem do plano. Passam a existir fisicamente no disco de uma reinstalação anterior — a limpar/renomear ao recriar a estrutura em RHEL, ver [infra/docs/04-storage-hdd-5tb.md](infra/docs/04-storage-hdd-5tb.md).

---

## Comandos Frequentes

```bash
# Ligar ao servidor via SSH (Tailscale / MagicDNS)
ssh homeserver
# ou: ssh ivan@100.112.247.104

# Ligar ao servidor via SSH (LAN, mDNS — o .local é obrigatório)
ssh homeserver.local

# Ligar ao servidor via SSH (LAN, Ethernet, IP estático confirmado)
ssh ivan@192.168.1.2

# Verificar estado do Tailscale
sudo tailscale status

# Verificar temperatura (headless)
watch -n 2 sensors

# Atualizar sistema
sudo dnf update -y

# Verificar estado da subscrição RHEL
sudo subscription-manager status

# Ligação gráfica X11 forwarding (a partir do WSL do acer, via WSLg; apps GTK4 precisam de -Y)
ssh -X homeserver xterm
```

---

## Estado do Projeto (Checklist)

> **Próximas tarefas prioritárias (por ordem) — continuar por aqui:**
> - [x] **Importar a chave GPG do repositório Tailscale de forma persistente** (confirmado a 2026-10-10): `sudo rpm --import https://pkgs.tailscale.com/stable/rhel/10/repo.gpg` — sem isto, qualquer `dnf` que toque no repo `tailscale-stable` fica preso a pedir confirmação `[y/N]`
> - [x] **Alternativa ao `xorg-x11-apps` para testar o X11 forwarding** — 2026-10-14: não é preciso instalar nada; a `gnome-calculator` e o `gnome-text-editor` já estão no servidor e servem de app de teste
> - [x] **Testar o X11 forwarding** — 2026-10-14, a partir do Omarchy (`asus`): `ssh -Y homeserver gnome-calculator` abre a janela no ecrã local (confirmado pelo Ivan). O `-X` (*untrusted*) **não funciona** com apps GTK4 ("XInput2 support not found"), por isso usa-se `-Y`, só para hosts de confiança. Do Acer: **testado a 2026-10-18 pelo WSL Kali + WSLg** (`ssh -X homeserver xterm`), sem VcXsrv
> - [x] Decidir se avança já a desativação de `PasswordAuthentication` no SSH do homeserver — **decidido e feito a 2026-10-15** (ver "Estado atual")
> - [x] Atualização de memória geral Claude no UX482: concluída a 2026-10-10. Os protocolos DAT estão no `CLAUDE.md` global e a memória sincroniza entre os PCs pelo repositório privado `claude-memoria`.

### Migração Rocky Linux → RHEL (reinstalação completa do servidor)

> Os pontos abaixo estavam concluídos em Rocky Linux e foram repostos a pendente porque serão refeitos do zero em RHEL. Ver [infra/docs/01-instalacao-rhel.md](infra/docs/01-instalacao-rhel.md).

- [x] Criar conta gratuita em developers.redhat.com e obter a subscrição Developer
- [x] Descarregar a ISO do RHEL — **DVD iso x86_64 (7.88 GB)**, não a Boot iso — ver [infra/docs/01-instalacao-rhel.md](infra/docs/01-instalacao-rhel.md)
- [x] Criar pen USB bootável com Rufus, modo DD Image
- [x] Instalar RHEL no ASUS X555L, modo "Server with GUI" (GNOME)
- [x] `subscription-manager register` — **sem `--auto-attach`** (opção removida no RHEL 10, usa Simple Content Access) — ver [infra/docs/05-subscription-manager.md](infra/docs/05-subscription-manager.md)
- [x] `dnf update -y` — confirmado indiretamente (sistema já em RHEL 10.2 "Coughlan", kernel atualizado)
- [x] Definir hostname `homeserver` (foi `homelan`/`hometail` de 2026-09-28 a 2026-10-13; voltou a `homeserver` nos dois)
- [x] Configurar IP estático no homeserver via `nmcli` (`192.168.1.2/24`) — **resolvido em 2026-08-09**: existiam dois perfis para `enp2s0` (`Wired connection 1`, automático/DHCP, e `enp2s0`, manual/estático, já configurado corretamente mas com `autoconnect: no`). Corrigido com `nmcli connection modify "Wired connection 1" connection.autoconnect no`, `nmcli connection modify enp2s0 connection.autoconnect yes` e `nmcli connection up enp2s0`. Confirmado via `ip -4 a show enp2s0` e `ip route show default`
- [x] Criar utilizador `ivan`, não-root, com sudo
- [x] Configurar modo headless (tampa fechada): passos 1 e 2 concluídos. ⚠️ **O passo 1 estava partido** (`logind.conf` sem `[Login]`); refeito a 2026-10-12 com um drop-in, e `HandleLidSwitch = ignore` confirmado com `busctl`. Ver [infra/docs/02-modo-headless.md](infra/docs/02-modo-headless.md) e [infra/docs/09-logind-journald.md](infra/docs/09-logind-journald.md)
- [x] Instalar e configurar SSH — `sshd` ativo, porta aberta na firewall, ligação testada — ver [infra/docs/03-ssh.md](infra/docs/03-ssh.md)
- [x] Configurar autenticação por chave SSH (ED25519) — **resolvido em 2026-08-09**: a causa real não era inconsistência, era ausência total — `~/.ssh` nem existia no servidor. Criado `~/.ssh` (`chmod 700`), `authorized_keys` (`chmod 600`) com a chave pública `id_ed25519` da DAT-WS-IA-01, e `restorecon -Rv ~/.ssh` para repor o contexto SELinux (`ssh_home_t`). Confirmado com ligação `ssh -o BatchMode=yes` bem-sucedida
- [x] Migrar o `dat-ws-ia-01` para a tailnet pessoal, renomear o computador Windows e o nó para `acer`, confirmar `acer.local` na LAN e atualizar o IP Tailscale nesta documentação — **2026-10-14** (`Rename-Computer` num PowerShell elevado; o primeiro login no Tailscale não ficou na conta pessoal e teve de ser repetido)
- [x] Apagar os nós da tailnet antiga (`digitalltogether.com`) — 2026-10-14
- [x] Desativar autenticação por password SSH (`PasswordAuthentication no`) — **feito a 2026-10-15**: primeiro juntou-se a chave do telemóvel (Termius, `ivan@redmi-note-14`) e testou-se por Wi-Fi e dados móveis; depois o drop-in `10-sem-password.conf`, com uma sessão SSH aberta como rede de segurança. Ver [infra/docs/03-ssh.md](infra/docs/03-ssh.md)
- [x] Limitar Cockpit e SSH à LAN e à tailnet na `firewalld` (o servidor tem IPv6 global, sem NAT) — **feito a 2026-10-15**, ver "Estado atual"
- [x] Configurar Avahi (mDNS) no homeserver: ativo desde 2026-09-28, resolve `homeserver.local` (era `homelan.local` até 2026-10-13; `deny-interfaces=tailscale0` desde essa data) (firewalld `mdns` aberto). Ver [network/docs/00-avahi-mdns.md](network/docs/00-avahi-mdns.md)
- [x] Remover o node antigo "homeserver" (Rocky Linux) no admin console do Tailscale
- [x] Instalar Tailscale no RHEL e autenticar (`tailscale up --hostname=homeserver`) — novo IP `100.98.31.9` (hoje `100.112.247.104`, tailnet pessoal desde 2026-10-13). Ver [network/docs/01-tailscale-instalacao.md](network/docs/01-tailscale-instalacao.md)
- [x] Testar acesso remoto via Tailscale/MagicDNS — confirmado a partir do DAT-WS-IA-01 (`ssh ivan@homeserver`); **restantes dispositivos testados a 2026-10-15**: `asus` e `acer` (LAN e tailnet) e telemóvel (Termius, Wi-Fi e só dados móveis), todos por chave
- [x] X11 forwarding funcional a partir do Omarchy — **2026-10-14** (`ssh -Y`; o `-X` falha com GTK4). Do Acer: **OK a 2026-10-18 pelo WSL Kali + WSLg** (`ssh -X homeserver xterm`; o VcXsrv deixou de ser preciso). Ver [infra/docs/06-acesso-grafico-x11.md](infra/docs/06-acesso-grafico-x11.md)
- [x] Ligar o HDD externo 5TB e montar via `fstab` em `/mnt/dados` — **feito a 2026-10-11** (UUID inalterado, sem reformatar). Ver [infra/docs/04-storage-hdd-5tb.md](infra/docs/04-storage-hdd-5tb.md), secção "Reposição em RHEL"
- [x] Reestruturar as pastas do HDD — **feito a 2026-10-11**: `filmes`/`series`/`musica` removidas (estavam vazias), `/mnt/dados/filecloud` criada; `/backups` e `/arquivo` mantidas. **Atualização 2026-10-12:** `filecloud/` e `arquivo/` apagadas pelo Ivan (vazias); fica só `backups/`
- [x] Regra `udev` do `hdparm` (`99-hdd-power.rules`) — **recriada a 2026-10-11** (não existia após a reinstalação), `APM_level = 254` confirmado
- [x] Confirmar com `sudo dnf makecache` se o repo `tailscale-stable` ainda falha a verificação GPG: **passou a 2026-10-12** (os 3 repos sem erros). O erro de 2026-10-11 era só por correr sem `sudo`
- [x] Testar reboot do servidor: **feito a 2026-10-12.** O HDD montou sozinho em `/mnt/dados`, a regra `udev` aplicou `APM_level = 254`, o `HandleLidSwitch` ficou `ignore` (tampa fechada, 0 mensagens de suspensão, logind a 0% de CPU), o `journalctl --list-boots` mostra 2 boots (journal persistente), o `traderscope.service` arrancou sozinho, o Wi-Fi ficou desligado (`autoconnect no`) e não há units `failed`
- [x] Decidir o recurso Wi-Fi (`wlp3s0`): **abandonado, mas reativável** (2026-10-12, `autoconnect no` aplicado e confirmado). Ver "Estado atual"
- [x] Teste SMART longo ao HDD: **concluído sem erros** a 2026-10-12 às 18:20 (`journalctl -u smartd`: "previous self-test completed without error"; confirmado a 2026-10-18)
- [x] **Confirmado 2026-11-12:** os `messages-2026*` do loop (~7 GB) já foram removidos pelo `logrotate` (weekly, rotate 4). Resta `messages-20261018` (392 MB, a cauda do loop), que sai sozinho na rotação de 15/11. `/` a 13%. Texto original: por volta de 2026-11-08, confirmar com `ls -lh /var/log/messages*` que o `logrotate` já removeu os `messages-2026*` antigos (~7 GB do loop do `logind`; decisão do Ivan: não apagar à mão). Ver [infra/docs/09-logind-journald.md](infra/docs/09-logind-journald.md)
- [x] Por volta de 2026-10-19: ver o crescimento real com `journalctl --disk-usage` e `ls -l /var/log/messages*` — **feito a 2026-10-19:** journal com 157 MB no total; o `/var/log/messages` atual tem 413 KB desde a rotação de 18/10 (~1,5 dias), contra ~1,8 GB por semana durante o loop do `logind`. Crescimento normal
- [x] HDD vigiado pelo `smartd` (2026-10-12): linha própria no `smartd.conf` (o `DEVICESCAN` não apanhava o disco USB) e teste longo automático no dia 1 de cada mês às 03h. Ver [infra/docs/04-storage-hdd-5tb.md](infra/docs/04-storage-hdd-5tb.md)
- [x] **Canal de alertas (tarefa 21, decidido pelo Ivan a 2026-10-18; concluído a 2026-10-20).** Motivo: os avisos iam para o correio local do root e as falhas passaram semanas sem ninguém ver (Wi-Fi em baixo desde 2026-09-01, loop do `logind`, TraderScope com código antigo). Decisões:
  - **ntfy.sh público** para os alertas ativos, com tópico aleatório comprido guardado só em `/etc/alerta.conf` (root, 600; nunca no repositório). Recebe-se **só no telemóvel** (Redmi Note 14, app ntfy). Rejeitados: email via `msmtp` (mais peças, o Ivan não lê o correio a tempo) e ntfy alojado no próprio servidor (morre com ele)
  - **healthchecks.io** (plano gratuito) como heartbeat externo: ping a cada 5 min, alerta ao fim de 10 min sem sinal. É o único que apanha o servidor morto ou sem rede
  - Fontes: `smartd` (wrapper que mantém o `smartdnotify` do RHEL e acrescenta o ntfy), drop-in global `OnFailure=` em `/etc/systemd/system/service.d/`, espaço em disco (85%) e **falta de corrente** (o portátil passa para a bateria)
  - SELinux fica em `Enforcing`; se o `smartd` (`fsdaemon_t`) não puder ir à rede, o envio passa por uma unit systemd à parte
  - Documento de estudo aprovado: `infra/docs/10-alertas-ntfy-healthchecks.md` (escrito no fim, com os resultados reais dos testes)
  - **Progresso:** passo 1 feito a 2026-10-18 (`/etc/alerta.conf` criado: root, 600, `etc_t`; app ntfy no Redmi com Início automático e bateria Sem restrições; 2 testes recebidos, o segundo com o ecrã bloqueado). **Passo 2 feito a 2026-10-20:** script `/usr/local/sbin/alerta` (root, 755, `bin_t`; cópia de referência em [infra/scripts/alerta](infra/scripts/alerta), sem segredos). Uso: `alerta [-p 1-5] [-t etiquetas] "Título" ["Mensagem"]` (sem mensagem lê o stdin, cortado a 3500 caracteres); põe `[homeserver]` no título, manda título/prioridade/etiquetas como parâmetros do URL (`curl --url-query`) para os acentos chegarem certos, tenta 3 vezes e regista no journal (`journalctl -t alerta`). Testes OK: p3 com etiqueta e acentos (ã ç é ô €), p2 via stdin, erro esperado sem root. **Atenção:** o `sudo` do RHEL usa `secure_path` sem `/usr/local/sbin`, por isso chama-se sempre pelo caminho completo. **Passo 3 (smartd) feito a 2026-10-20, pelo plano B:** o wrapper em `-M exec` falhou com o SELinux, como previsto (o smartd executa-o no domínio `smartdwarn_t`, sem DNS, sockets nem `/dev/log`: o `curl` deu "Could not resolve host"). Rejeitado: módulo SELinux à medida (`audit2allow`), porque abria um domínio confinado (fica como exercício RHCSA). Solução: o `smartd.conf` ficou **como o RHEL o deixou** (reposto do `smartd.conf.bak-2026-10-20`) e um serviço à parte, `alerta-smartd.service` (`unconfined_service_t`, enabled), segue o journal do smartd (`-t smartd`, prioridade 0–3, onde o smartd regista os problemas reais) e manda-os com prioridade 5. Linhas em rajada (≤5 s) vão num só alerta; o mesmo texto (números ignorados) não se repete durante 6 h. Cópias em [infra/scripts/](infra/scripts/). Teste OK com `logger -t smartd -p daemon.crit`: um alerta, repetição suprimida, sem negações SELinux. Lição: o "Não incomodar" do telemóvel retém também a prioridade 5. **Decisão do Ivan (2026-10-20): o Não incomodar é sempre respeitado, também depois do TraderScope ir para produção.** Motivo: nenhum alerta justifica intervir de madrugada (SMART avisa com dias de antecedência, a bateria desliga de forma limpa a 2%, perder os dados de um jogo não compensa). Consequência para o desenho: o que tiver de correr 24/7 (TraderScope, tarefa 13(e)) tem de **recuperar sozinho** (`Restart=` no systemd), sem depender de alguém acordar. **Passo 4 (`OnFailure=`) feito a 2026-10-20:** drop-in global `/etc/systemd/system/service.d/10-alerta-falha.conf` (`OnFailure=alerta-falha@%N.service`, padrão do `man systemd.unit`) → `alerta-falha@.service` → `/usr/local/sbin/alerta-falha` (motivo, código de saída, reinícios e últimas 15 linhas do log; prioridade 4; a mesma unit só alerta uma vez em 6 h). Anti-recursão: `alerta-falha@.service.d/10-alerta-falha.conf → /dev/null`. Serviços com `Restart=` só alertam quando esgotam os reinícios. Teste OK com um `teste-falha.service` (exit 3, apagado a seguir): 1 alerta, 2.ª falha suprimida, sem negações SELinux. Cópias em [infra/scripts/](infra/scripts/). **Passo 5 (healthchecks.io) feito a 2026-10-20:** conta gratuita com o Gmail pessoal, check `homeserver` (Simple, período 5 min, tolerância 10 min, ou seja ~15 min até ao aviso), integrações email + ntfy (mesmo tópico; "down" = High, "up" = Default; teste recebido). No servidor: `HC_PING_URL` acrescentado ao `/etc/alerta.conf` (pedido sem eco, backup `alerta.conf.bak-2026-10-20`), `alerta-heartbeat.timer` (1 min após o arranque, depois a cada 5 min) → `alerta-heartbeat.service` → `/usr/local/sbin/alerta-heartbeat`. O heartbeat sai sempre com 0 (uma falha pontual só fica no journal, `-t alerta-heartbeat`; quem avisa é o healthchecks.io). Primeiro ping às 11:03 com sucesso. Cópias em [infra/scripts/](infra/scripts/). **Passos 6 e 7 instalados a 2026-10-20** num só script, `/usr/local/sbin/alerta-verifica` (`alerta-verifica.timer`, a cada 1 min, 2 min após o arranque): **disco** avisa aos 85% (p4), repete a cada 24 h enquanto estiver acima e limpa abaixo dos 80%; teste OK com o limite baixado para 60% (`ALERTA_LIMITE_DISCO=60`, só para testes): o `/boot` a 65% gerou um alerta e a repetição foi suprimida. **Corrente** (`/sys/class/power_supply/AC0/online`): "Sem corrente desde as HH:MM" (p4), "Corrente reposta às HH:MM" (p3) e um aviso aos 20% de bateria. Um aviso só fica dado depois de o envio correr bem, por isso num corte geral (o router também cai) sai com a hora real quando a rede voltar; até lá avisa o healthchecks.io. Cópias em [infra/scripts/](infra/scripts/). **Concluído a 2026-10-20**, com o documento de estudo [infra/docs/10-alertas-ntfy-healthchecks.md](infra/docs/10-alertas-ntfy-healthchecks.md) (comandos, testes e troubleshooting)
- [x] **`dnf-automatic` + `dnf-verifica` instalados e testados a 2026-10-31** (teste de ponta a ponta: "OK: 2 kernels com initramfs legível, /boot com 326 MB livres" + alerta "Reinício necessário" enviado). `installonly_limit=2`, kernel 55.9.1 removido, initramfs recriados
- [x] Reinício para o kernel 6.12.0-211.69.1 e validação (2026-10-31): 77 atualizações normais aplicadas antes; kernel novo ativo, "Reboot should not be necessary", 0 units `failed`; testes do caminho de falha (`OnFailure=`) e de um initramfs cortado OK. **Bug corrigido** no `alerta-falha` da tarefa 21 (código de saída e reinícios trocados)
- [x] **Atualizações normais com confirmação do Ivan (decisão de 2026-10-31):** `dnf-aviso-mensal.timer` (dia 1, 11:00) avisa por ntfy p3 com link para o Cockpit (`https://homeserver:9090/updates`), onde o Ivan revê e instala. Rejeitado: botão "Aplicar" no ntfy (um tópico a ouvir dava ações de root a quem o soubesse). O `alerta` ganhou a opção `-u link`
- [x] Documento de estudo [infra/docs/11-dnf-automatic.md](infra/docs/11-dnf-automatic.md) (2026-10-31, com os resultados reais)
- [x] 2026-11-01: confirmar a primeira execução real (`journalctl -u dnf-automatic`, check `homeserver-dnf` a verde) e o primeiro aviso mensal (11:00). **Confirmado a 2026-11-23 pelo journal:** `dnf-automatic` a 01/11 às 06:03 (`dnf-verifica` OK, 282 MB livres) e `dnf-aviso-mensal` a 01/11 às 11:00, os dois sem erros
- [ ] Por avaliar: initramfs de 159 MB (hostonly; normal 40–70 MB, suspeita de firmware de GPU) e o kdump (~45 MB por kernel no `/boot`)
- [x] Redeploy do TraderScope em 24/7 (tarefa 13(e)): **feito nas sessões do 002, unit de 2026-11-07**; verificado ativo a 2026-11-23. Ver `PLANO.md` (M7) no repositório `002-26-traderscope`
- [x] **Testes de reinício e arranque sem o HDD1TB (tarefa 48), 2026-11-23**, mais as correções do `rest-server` (espera pelo IP) e do `alerta-verifica` (HDD1TB sem montagem). Ver [infra/docs/12-hdd1tb-disco-backups.md](infra/docs/12-hdd1tb-disco-backups.md)
- [ ] `OnFailure=` no `restic-backup.service` do asus (repositório `omarchy-config`), para o asus também avisar quando um backup falha
- [x] **Arrancar em `multi-user.target`** (proposta de 2026-10-19, aceite pelo Ivan e **feita a 2026-10-21**, tarefa 30(d)): `systemctl set-default multi-user.target` + `isolate`; GDM `inactive`, RAM usada passou de ~1,1 GB para ~840 MB. Os pacotes do "Server with GUI" ficam instalados. Motivos: um serviço a menos ligado 24/7 num servidor e objetivo do RHCSA. A RAM não era argumento: o servidor tinha memória de sobra. Testado logo a seguir: SSH, Cockpit (HTTP 200), `tailscaled`, nenhuma unidade falhada, e X11 forwarding (`ssh -Y` + `gnome-calculator` abriu no `asus`). A GUI local liga-se a pedido com `sudo systemctl isolate graphical.target`; para desfazer de vez, `sudo systemctl set-default graphical.target`.
- **Ideia estacionada (2026-10-19, não é tarefa):** media center ligado à TV. Fica fora do âmbito atual (só o TraderScope) até o Ivan o reabrir. O plano de backups do asus (tarefa 29) já põe os media em `/mnt/dados/media` em formato legível, por `rsync`
- [x] Navidrome instalado (2026-11-23): Podman sem root + Quadlet, utilizador `navidrome`, `tailscale serve` :4533, espelho da música com `--delete` ([media/docs/01-navidrome.md](media/docs/01-navidrome.md))
- [x] Navidrome: cortes no telemóvel RESOLVIDOS (2026-11-27): passos HyperOS + Opus 128 só no player do Redmi, validado em Wi-Fi e dados móveis; Symfonium dispensado ([media/docs/01-navidrome.md](media/docs/01-navidrome.md))
- [ ] Navidrome: reinício do servidor (as capas dos 13 álbuns sem capa foram ELIMINADAS pelo Ivan a 2026-12-03; o alerta ntfy em falha foi ELIMINADO pelo Ivan a 2026-11-28 e o backup de `/home/navidrome/data` ELIMINADO pelo Ivan a 2026-12-03: não se fazem)
- [x] Navidrome: buffering no Redmi resolvido (bateria da Tailscale/Symfonium sem restrições; confirmado pelo Ivan a 2026-11-24)
- [ ] Navidrome: Full scan (2290 de 2429 faixas importadas a 2026-11-24, nenhum varrimento desde 23/11 20:42), apagar as 18 playlists fantasma (m3u), investigar a falha do vigilante
- [x] Podman sem root partido para todos os utilizadores (podman 6.1.4 + containers-common 5.8, desde 2026-11-20): decidir `rootless_storage_path` em `/etc/containers/storage.conf` ou esperar pela atualização. **2026-12-03: o `containers-common` 6.1-2.el10_3 (+ `-extra`) JÁ ESTÁ no repositório AppStream; não entrou porque o `dnf-automatic` tem `upgrade_type = security` e o podman 6.1.4 veio como atualização de segurança, mas o containers-common não. Solução = `sudo dnf upgrade containers-common containers-common-extra` (Ivan) → testar `podman info` como `ivan` → depois decidir se o `storage.conf` do navidrome fica ou sai.** **RESOLVIDO 2026-12-03 ~15:15:** Ivan atualizou para 6.1-2.el10_3; `podman info` como `ivan` → `~/.local/share/containers/storage` (overlay), contentor de teste ubi-micro arrancou sem root (imagem apagada a seguir), Navidrome continua 200 em `/ping`.
- [ ] Retirar o `storage.conf` por utilizador do navidrome (media/docs/01 §4) daqui a uns dias, se nada falhar (rec. Kody: não mexer em duas coisas ao mesmo tempo)
- [ ] **Janela de manutenção depois de 05/12 (plano aprovado pelo Ivan a 2026-12-03)** — substitui o simples "reinício para o kernel 264.22.1". **Achado de 03/12:** ~250 pacotes pendentes, incluindo `redhat-release 10.2-21 → 10.3-15`; o sistema diz-se 10.2, mas o kernel, o podman e outros já são `el10_3` (só entraram as erratas de segurança) → estado **misturado 10.2/10.3**, a mesma causa da avaria do Podman sem root. Passos: (1) fora de horário de jogos, depois de confirmar o backup das 04:00 da TraderScope; (2) SSH pela **LAN** (`ssh ivan@homeserver.local`), porque o lote inclui o `tailscale` 1.104 → 1.106; (3) `sudo dnf upgrade --refresh`, revendo a transação antes do `y`; (4) reiniciar; (5) validar a TraderScope (`NRestarts=0`, 8765 `/login` 200; o venv usa `/usr/bin/python3.12`, que passa a 3.12.16), o Navidrome (Podman sem root, `/ping` 200), o rest-server, a Tailscale e o smartd; (6) retirar o `storage.conf` do navidrome (item acima) e testar; (7) passar o dnf-automatic para **`upgrade_type = default` + `apply_updates = no`** (só descarrega e avisa por ntfy; o Ivan aplica, idealmente 1× por semana a seguir ao aviso). **Porquê (decisão do Ivan 2026-12-03):** o modo `security` deixa pares desencontrados e versões menores a meio; com `default` + aplicação automática entrariam versões menores sem supervisão num servidor 24/7. **Contrapartida aceite:** as correções de segurança deixam de entrar sozinhas, por isso depende da disciplina de aplicar depois do aviso. Rever o `dnf-aviso-mensal` e o `dnf-verifica` com o novo modo e atualizar o [doc 11](infra/docs/11-dnf-automatic.md) e o bloco "Atualizações de segurança automáticas" no topo deste ficheiro. **Nota:** o `dnf check-update` sem root pede para importar a chave da Tailscale (957F5868); é um falso alarme: a chave já está na base de dados do rpm, e só o root a pode importar.
- [ ] Praticar RHCSA: utilizadores/grupos, permissões, LVM/storage, systemd, firewalld, SELinux, containers (Podman) — maioritariamente via CLI
- [x] Checklist de validação final: SSH, Tailscale e X11 a partir de todos os dispositivos. **Feita a 2026-10-15:** SSH só por chave a partir de `asus`, `acer` e telemóvel (LAN e tailnet; password e IPv6 global recusados); `tailscale ping` direto pela LAN; X11 com `ssh -Y` a partir do `asus` e com `ssh -X` a partir do `acer` (WSL Kali + WSLg, 2026-10-18). xrdp, FileCloud e TraderShark saíram do plano a 2026-10-18; o TraderScope terá validação própria quando voltar

### Independente do SO (não afetado pela reinstalação; tem itens concluídos e pendentes)

- [x] Configurar DHCP Reservation no router para DAT-WS-IA-01, ZenBook e Smart TV
- [x] Recolher MAC Ethernet USB-C do ZenBook (`00-E0-4C-4D-25-20`) e criar reserva
- [x] Actualizar toda a documentação para referenciar nodes com hostname + IP
- [x] Reiniciar dispositivos para aplicar novos IPs reservados e verificar com `ipconfig` — DAT-WS-IA-01 Wi-Fi `.100` ✅ · ZenBook Wi-Fi `.110` ✅ · ZenBook Ethernet USB-C `.111` ✅ · DAT-WS-IA-01 Ethernet `.101` ✅ (porta nativa Killer E2600)
- [x] Ligar HDD externo 5TB ao homeserver e montar via SSH (formatado em XFS, configurado `/etc/fstab` com UUID + `nofail`) — feito em Rocky Linux, disco e formatação mantêm-se após a reinstalação
- [x] Configurar estrutura de pastas no HDD (`/mnt/dados/filmes`, `/mnt/dados/series`, `/mnt/dados/musica`, `/mnt/dados/backups`, `/mnt/dados/arquivo`) — ⚠️ estrutura superada em 2026-08-05: `filmes`/`series`/`musica` saem do plano (Jellyfin/Navidrome removidos), ver tarefa de reestruturação para `/mnt/dados/filecloud` na secção de migração acima
- [x] Desativar spin-down do HDD externo via `hdparm` para evitar delays de acesso — `hdparm -B 254 -S 0` aplicado e tornado persistente via regra `udev` (`99-hdd-power.rules`), validado em [infra/docs/04-storage-hdd-5tb.md](infra/docs/04-storage-hdd-5tb.md) — regra `udev` precisa de ser recriada após reinstalação do SO (fica em `/etc`, não sobrevive)
- [x] Instalar e ativar OpenSSH Server na ZenBook Duo UX482 (`sshd` a correr, arranque automático configurado, firewall `OpenSSH-Server-In-TCP` ativo, perfis de rede Wi-Fi e Tailscale confirmados como `Private`)
- [x] Instalar e ativar OpenSSH Server no DAT-WS-IA-01 (`sshd` a correr, arranque automático configurado, firewall `OpenSSH-Server-In-TCP` ativo — só se aplica ao perfil `Private`; perfil de rede Wi-Fi corrigido de `Public` para `Private` para paridade com a ZenBook e para o SSH ficar de facto acessível por essa rede)
- [~] ~~Configurar autenticação por chave SSH na ZenBook (decisão tomada: chaves sempre, sem password — ver política de autenticação SSH abaixo). Conta é Administrador, por isso o OpenSSH Server do Windows exige a chave pública em `C:\ProgramData\ssh\administrators_authorized_keys`, não no `authorized_keys` normal do utilizador~~ **Obsoleto (2026-10-10): a ZenBook deixou de ter Windows (agora Omarchy).**
- [~] ~~Testar `ssh ivana@localhost` na ZenBook com a chave configurada~~ **Obsoleto (2026-10-10): a ZenBook deixou de ter Windows (agora Omarchy).**
- [~] ~~Testar SSH à ZenBook a partir de outro dispositivo (LAN e/ou Tailscale) — depende do ponto anterior~~ **Obsoleto (2026-10-10): a ZenBook deixou de ter Windows (agora Omarchy).**
- [x] Replicar a configuração de `administrators_authorized_keys` no DAT-WS-IA-01 (chave própria ED25519 adicionada, ACLs corrigidas — `SYSTEM:F` + `BUILTIN\Administrators:F`) — **mas autenticação por chave ainda não funciona, ver bloqueio abaixo**
- [~] **Obsoleto (2026-10-19): não há SSH de entrada nos portáteis (decisão de 2026-10-14) e o OpenSSH Server do `acer` foi desativado a 2026-10-15, por isso o bloqueio deixou de importar.** ~~⚠️ **Bloqueio descoberto:** a conta Windows da DAT-WS-IA-01 é Azure AD cloud-only (`azuread\ivanalmeida`, SID `S-1-12-1-...`), e o `sshd` do Windows não consegue resolver esta identidade para login (`LookupAccountName`/`LogonUser` falham) — testados username simples, `AzureAD\user` e o SID direto, todos rejeitados como `Invalid user` no log do Event Viewer (`OpenSSH/Operational`), mesmo com a chave pública corretamente instalada. É uma limitação conhecida da plataforma (contas Azure AD Joined "cloud-only", sem AD on-premises por trás), não um erro de configuração. Contorno recomendado: criar conta local dedicada ao SSH. **Decisão pendente** até se confirmar se a ZenBook tem o mesmo problema~~
- [~] ~~Verificar se a ZenBook tem o mesmo problema de conta Azure AD cloud-only (`whoami /user` — SID a começar por `S-1-12-1-` confirma; `dsregcmd /status` — `AzureAdJoined : YES` confirma) antes de decidir a estratégia de contorno para autenticação por chave SSH nas duas máquinas Windows~~ **Obsoleto (2026-10-10): a ZenBook deixou de ter Windows (agora Omarchy).**
- [x] Rever todos os nodes da tailnet quanto à autenticação SSH por chave. **Concluído a 2026-10-15** (ver "Estado atual"): o OpenSSH Server do `acer` ficou desativado e o telemóvel entra por chave (Termius); a password está desligada no homeserver. **Âmbito decidido pelo Ivan a 2026-10-14:** o que conta é o homeserver aceitar só chave; **não se abre SSH de entrada nos portáteis** (`asus` tem o `sshd` desligado; no `acer` o servidor OpenSSH chegou a ser configurado em 2026-08 e falta confirmar que está desligado), porque ninguém precisa dele e seria só superfície de ataque. Estado: `asus` e `acer` entram no homeserver só com chave (tailnet e LAN) ✅; falta o telemóvel (Termius ainda entra por password; resolve-se com a desativação de `PasswordAuthentication` acima)
- [~] ~~Avaliar node a node se a autenticação por password deve ser desativada, ou mantida ativa como failsafe (decisão manual por node, não automática)~~ **Obsoleto (2026-10-19):** o único nó com SSH de entrada é o homeserver, e lá a password foi desligada a 2026-10-15.
- [x] Desinstalar Devolutions RDM na ZenBook (confirmado via `winget list` — já não aparece instalada)
- [x] Desinstalar a Devolutions RDM do `acer` (ex-DAT-WS-IA-01): **feito pelo Ivan a 2026-10-20** (tarefa 30(a) da lista geral), com o Windows Update corrido no mesmo dia
- [x] Adicionar tablet à tailnet e à documentação — **concluído a 2026-10-21** (tarefa 30(b)). Teste fora de casa com o tablet no hotspot do telemóvel (dados móveis, sem o Wi-Fi de casa): `tailscale ping` a partir do Asus = ligação **direta** (IP público da rede móvel, ~150 ms); a partir do homeserver = só por **relay DERP** (`mad`, ~145–245 ms, "direct connection not established"; suspeita: firewalld a bloquear o UDP de entrada do Tailscale, por ver, sem impacto); Cockpit `https://homeserver:9090` abriu no tablet; SSH por Termius com a chave `ivan@tab-s8-de-ivan` entrou. IP/hostname/modelo preenchidos em `CLAUDE.md`, `README.md`, `network/README.md`, `docs/network-inventory.md` e `docs/diagrama-rede.md`

> Nota: o teste de acesso remoto via Tailscale ficou reposto a pendente na secção "Migração Rocky Linux → RHEL" acima, por depender do SO do servidor. A Smart TV deixa de ter um papel definido no projeto — estava só ligada ao Jellyfin, que saiu do âmbito (ver Notas Importantes). Os sub-projetos Web Server + Cloudflare e Guacamole foram retirados a 2026-10-18 (ver Estado atual).

---

## Notas Importantes

- Servidor é **headless** — tampa fechada, sem monitor nem teclado (a exceção para o TraderShark caiu com a saída dele do plano, a 2026-10-18)
- ~~**Servidor com duas interfaces de rede ativas em permanência** (decisão de 2026-08-07): Ethernet (principal, ligado à rack, IP estático `192.168.1.2` confirmado) + Wi-Fi (IP dinâmico, atualmente `192.168.1.146`, fallback de acesso, decisão explícita do Ivan de não desligar — sem reserva DHCP por agora, decisão reconfirmada em 2026-08-09)~~ **Superado a 2026-10-12:** o recurso Wi-Fi foi abandonado (reativável), ver "Estado atual"
- A avaria na placa de som é **completamente irrelevante** para o funcionamento como servidor
- O acesso remoto (terminal ou gráfico) é feito **exclusivamente via Tailscale** quando fora da rede local
- **Smart TV sem papel definido no projeto** (desde 2026-08-05) — estava na tailnet/inventário só para aceder ao Jellyfin; com o Jellyfin removido, mantém-se como dispositivo de inventário de rede, mas sem função ativa até se decidir um novo uso
- RHEL suporta **sessões SSH simultâneas ilimitadas** (mesmo comportamento que o Rocky Linux, ambos baseados em OpenSSH/systemd)
- Windows 11 Pro limita a **1 sessão RDP** simultânea
- Monitorizar temperatura nas primeiras horas com tampa fechada
- A GUI instalada (GNOME, modo "Server with GUI") **não interfere** com o SSH — são serviços independentes
- A subscrição RHEL Developer cobre uso de **desenvolvimento individual**, não produção em equipa
- Para o RHCSA, a prática deve manter-se maioritariamente em CLI, mesmo com o GNOME instalado
- **Política de autenticação SSH:** preferência do Ivan é sempre chave SSH, nunca password, em todos os nodes da tailnet. Ao configurar SSH num node novo (ou rever um existente), a chave é a opção por defeito — não propor password como alternativa igualmente válida. Password authentication só se mantém ativa como failsafe mediante avaliação manual e explícita por node (não é o default). Homeserver cumpria isto em Rocky Linux (chave ED25519, password desativada) — **a repetir do zero após a reinstalação em RHEL**; nos portáteis (`asus`, `acer`) **não há SSH de entrada** (decisão de 2026-10-14): só são clientes
- **Limitação Azure AD + OpenSSH (Windows):** contas Windows "Azure AD Joined" cloud-only (sem AD on-premises por trás — SID `S-1-12-1-...`) não são resolvíveis pelo `sshd.exe` do Windows para autenticação (nenhum formato de username funciona: simples, `AzureAD\user`, ou SID direto). Confirmado na DAT-WS-IA-01. Antes de configurar chaves SSH num node Windows, confirmar primeiro o tipo de conta (`whoami /user` + `dsregcmd /status`) — se for Azure AD cloud-only, a chave SSH só funciona associada a uma conta local dedicada, não à conta principal do Ivan
- **`subscription-manager status` mostrar "Registered" (não "Current") é o esperado** — RHEL 10 Developer usa Simple Content Access (SCA), que elimina o conceito de entitlements "Current"/"Expired"; basta estar registado numa org com SCA para os repositórios funcionarem (confirmado com `dnf repolist` a mostrar `appstream`/`baseos` populados). Não é um problema a corrigir
- **Surfshark não instalado** — decisão de 2026-08-09; só fazia falta ao TraderShark, que saiu do plano a 2026-10-18
- **Reserva DHCP do Wi-Fi do servidor não criada** (o recurso Wi-Fi foi abandonado a 2026-10-12; criar a reserva só se for reativado) — decisão de 2026-08-09: manter IP dinâmico por agora (MAC confirmado: `80:a5:89:93:a6:fb`, para quando fizer sentido criar a reserva)
- **Devolutions RDM abandonado** — decidido não usar como gestor central de ligações. SSH fica no Warp (já usado, com IA), RDP fica no cliente nativo do Windows (`mstsc`, mesmo motor RDP que o RDM usaria por baixo). A centralização de ligações chegou a estar prevista no Guacamole, retirado do plano a 2026-10-18

---

## Convenções de Trabalho

- Língua: **Português de Portugal (PT)**
- Assistente: **Kody**
- Utilizador: **Ivan**
- Toda a documentação deste projeto é escrita em PT

---

## Convenção: Documentos de Estudo por Serviço/Integração

> Segue o protocolo global "Documentos de Estudo por Serviço/Integração" (memória geral do Ivan) — **perguntar sempre antes de criar**, nunca criar automaticamente. Este projeto não é exceção a essa regra.

Sempre que se instala/configura um **serviço ou capacidade nova e significativa** no projeto (ex: Avahi, Tailscale, montagem de disco, hardening SSH, firewalld, TraderScope em 24/7), **perguntar ao Ivan** se quer um documento de estudo dedicado antes de o criar. **Não aplicar a comandos triviais ou correções pontuais** — só a trabalho que introduz algo novo e relevante ao projeto.

**Localização:** `<área>/docs/NN-nome-do-topico.md` (ex: `network/docs/00-avahi-mdns.md`, `infra/docs/03-ssh.md`), seguindo a numeração sequencial já usada em cada pasta. Serviços em `services/<nome>/` recebem também a sua própria subpasta `docs/`.

**Estrutura obrigatória do documento** (modelo validado em `network/docs/00-avahi-mdns.md`):

1. **O que é** — explicação do conceito/protocolo/serviço
2. **Aplicabilidade** — onde e como se usa em geral
3. **Pertinência para este projeto** — porquê foi necessário aqui, alternativas avaliadas e razão da escolha (tabela comparativa quando fizer sentido)
4. **Comandos utilizados** — cada comando em bloco de código, seguido de explicação de **cada flag/switch individualmente** (o que cada opção faz e o que aconteceria sem ela)
5. **Teste de validação** — comandos e resultado que confirmou funcionamento, incluindo o que falta testar
6. **Comandos de referência/troubleshooting** — extras úteis para o futuro

**Objetivo:** material de estudo pessoal para o Ivan (aprendizagem de Linux/redes do zero) e, futuramente, base para uma versão sanitizada (sem IPs/MACs/hostnames reais) para portfolio público. **Este repositório é público** (decisão do Ivan a 2026-10-08), apesar de conter dados reais da rede doméstica. Uma versão de portfólio anonimizada continua a ser um repositório separado, criado só quando o Ivan o pedir explicitamente.
