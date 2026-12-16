# success
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

Set-ExecutionPolicy Bypass -Scope Process -Force

# fix
Set-ExecutionPolicy Bypass -Scope Process -Force
Invoke-WebRequest -Uri "https://dot.net/v1/dotnet-install.ps1" -OutFile "$env:TEMP\dotnet-install.ps1"
& "$env:TEMP\dotnet-install.ps1" -Channel LTS

# fix2
powershell -NoProfile -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri 'https://dot.net/v1/dotnet-install.ps1' -OutFile '%TEMP%\dotnet-install.ps1'; '%TEMP%\dotnet-install.ps1' -Channel LTS"

powershell -NoProfile -Command "[Environment]::SetEnvironmentVariable('DOTNET_ROOT', '%LocalAppData%\Microsoft\dotnet', 'User'); $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if ($p -notlike '*Microsoft\dotnet*') { [Environment]::SetEnvironmentVariable('Path', '%LocalAppData%\Microsoft\dotnet;' + $p, 'User') }"

# alt 
setx DOTNET_ROOT "%LocalAppData%\Microsoft\dotnet"
setx PATH "%LocalAppData%\Microsoft\dotnet;%PATH%"

dotnet --info

# download
New-Item -ItemType Directory -Force -Path "C:\Temp"
Invoke-WebRequest -Uri "https://dot.net/v1/dotnet-install.ps1" -OutFile "C:\Temp\dotnet-install.ps1"



C:\Temp\dotnet-install.ps1 -Channel LTS


# ps1
$settingsPath = "$env:APPDATA\Code\User\settings.json"
$dotnetExe = "$env:LOCALAPPDATA\Microsoft\dotnet\dotnet.exe"

if (Test-Path $dotnetExe) {
    $json = if (Test-Path $settingsPath) { Get-Content $settingsPath -Raw | ConvertFrom-Json } else { [PSCustomObject]@{} }
    $paths = @(
        @{ extensionId = "ms-dotnettools.csharp"; path = $dotnetExe },
        @{ extensionId = "ms-dotnettools.csdevkit"; path = $dotnetExe }
    )
    $json | Add-Member -NotePropertyName "dotnetAcquisitionExtension.existingDotnetPath" -NotePropertyValue $paths -Force
    $json | ConvertTo-Json -Depth 5 | Set-Content $settingsPath -Encoding UTF8
    Write-Host "Готово! Перезапустите VS Code."
} else {
    Write-Host "Файл dotnet.exe не найден по пути $dotnetExe"
}
