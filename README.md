# Dell Inspiron 5566 — 400 MHz CPU Throttling Fix (BD PROCHOT)

This README contains the same explanation twice: **English** first, then **Português (pt-BR)**.

---

## English

### The problem

On some Dell laptops, removing or losing the battery makes the firmware assert **BD PROCHOT** (*Bi-Directional Processor Hot*). The Intel CPU — a Core i5-7200U in the Inspiron 5566 — is then locked at 400 MHz regardless of its actual temperature or workload.

### How it works

Model-Specific Register `0x1FC` (`MSR_POWER_CTL`) controls power-management flags:

- **Bit 0:** `BD PROCHOT` (`1` = enabled, `0` = disabled)
- **Bit 1:** `C1E Enable` (`1` = enabled)

Writing `2` (`0b0010`) clears the `BD PROCHOT` bit while keeping `C1E` enabled, lifting the artificial frequency cap. MSRs are volatile and reset on every reboot, which is why a systemd service applies the write at boot.

### The script in this repository

`commandblaster` is the one-line script recording the command:

```bash
sudo wrmsr 0x1FC 2
```

Run it manually with `bash commandblaster`, or copy the line into a terminal. It needs root and the `msr-tools` package. If the `msr` module is not loaded, load it with `sudo modprobe msr`.

### Prerequisites

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y msr-tools

# Arch Linux
sudo pacman -S msr-tools

# Fedora
sudo dnf install msr-tools
```

### Install the boot service

Create `/etc/systemd/system/wrmsr-1fc.service`:

```ini
[Unit]
Description=Write MSR 0x1FC value 2
After=sysinit.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/wrmsr 0x1FC 2
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Then enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wrmsr-1fc.service
```

### Verify

```bash
sudo rdmsr 0x1FC          # expected: 2
systemctl status wrmsr-1fc.service
lscpu | grep MHz          # should no longer be stuck at 400 MHz
```

### Warning

A hardcoded `2` overwrites all 64 bits of `MSR 0x1FC`. This is verified on the Intel Core i5-7200U in the Inspiron 5566; on other CPU generations, read the default with `sudo rdmsr 0x1FC` before applying and preserve the bits you need. Disabling `BD PROCHOT` also bypasses external thermal throttling triggers (VRM or GPU overheating); internal CPU thermal protection (`PROCHOT`) remains active.

### Remove

```bash
sudo systemctl disable wrmsr-1fc.service
sudo rm /etc/systemd/system/wrmsr-1fc.service
sudo systemctl daemon-reload
```

`disable` removes the boot link, `rm` deletes the unit file, and `daemon-reload` clears systemd's record.

---

## Português (pt-BR)

### O problema

Em alguns notebooks Dell, remover a bateria ou tê-la danificada faz o firmware ativar o **BD PROCHOT** (*Bi-Directional Processor Hot*). O processador Intel — Core i5-7200U no Inspiron 5566 — fica travado em 400 MHz independentemente da temperatura real ou da carga de trabalho.

### Como funciona

O registrador de modo específico (MSR) `0x1FC` (`MSR_POWER_CTL`) controla sinalizações de gerenciamento de energia:

- **Bit 0:** `BD PROCHOT` (`1` = ativado, `0` = desativado)
- **Bit 1:** `C1E Enable` (`1` = ativado)

Escrever `2` (`0b0010`) limpa o bit `BD PROCHOT` e mantém o `C1E` ativado, removendo o limite artificial de frequência. MSRs são voláteis e voltam ao valor inicial a cada reinício; por isso um serviço systemd aplica a escrita no boot.

### O script neste repositório

`commandblaster` é o script de uma linha que registra o comando:

```bash
sudo wrmsr 0x1FC 2
```

Execute manualmente com `bash commandblaster` ou copie a linha no terminal. Requer root e o pacote `msr-tools`. Se o módulo `msr` não estiver carregado, carregue com `sudo modprobe msr`.

### Pré-requisitos

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y msr-tools

# Arch Linux
sudo pacman -S msr-tools

# Fedora
sudo dnf install msr-tools
```

### Instalar o serviço no boot

Crie `/etc/systemd/system/wrmsr-1fc.service`:

```ini
[Unit]
Description=Write MSR 0x1FC value 2
After=sysinit.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/wrmsr 0x1FC 2
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Depois habilite:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wrmsr-1fc.service
```

### Verificar

```bash
sudo rdmsr 0x1FC          # esperado: 2
systemctl status wrmsr-1fc.service
lscpu | grep MHz          # não deve ficar preso em 400 MHz
```

### Aviso

Escrever `2` fixo sobrescreve todos os 64 bits do `MSR 0x1FC`. Isso foi verificado no Core i5-7200U do Inspiron 5566; em outras gerações de CPU, leia o valor padrão com `sudo rdmsr 0x1FC` antes de aplicar e preserve os bits necessários. Desativar o `BD PROCHOT` também ignora gatilhos térmicos externos (superaquecimento de VRM ou GPU); a proteção térmica interna da CPU (`PROCHOT`) continua ativa.

### Desfazer

```bash
sudo systemctl disable wrmsr-1fc.service
sudo rm /etc/systemd/system/wrmsr-1fc.service
sudo systemctl daemon-reload
```

O `disable` remove o link de inicialização, o `rm` apaga o arquivo de serviço e o `daemon-reload` limpa o registro no systemd.
