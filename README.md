# XM Urubu

Urubu pixel art de manto rubro-negro que vive em cima da barra de tarefas do Windows: anda
conduzindo a bola, faz embaixadinha, gira a bola na asa, chuta pro gol (a trave aparece na borda
da tela e a bola volta rolando), comemora, canta, balanca a bandeira, toca surdo, acende
sinalizador e voa com a bola nas garras.
Um arquivo so (`urubu.exe`), sem GIF nem pasta junto. Windows 10/11 64 bits.

## Instalar (PowerShell)

```powershell
$ProgressPreference='SilentlyContinue'; $d="$env:LOCALAPPDATA\XM Urubu"; Stop-Process -Name urubu -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://github.com/xmtt1337/xm-urubu/releases/latest/download/urubu.exe" -OutFile "$d\urubu.exe"; Start-Process "$d\urubu.exe"
```

Rodar de novo o mesmo comando atualiza para a versao mais recente.

## Usar

- Clique: ele reage. Arrastar: segura ele (da pra arremessar, ele desce planando).
- Clique direito nele ou no icone perto do relogio: todas as acoes, tamanho, atravessar cliques,
  iniciar com o Windows e sair.
