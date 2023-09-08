https://www.thewindowsclub.com/install-google-chrome-using-windows-powershell

1. First find the command(s) that you want for your vm (in this case to install chrome when you don't have a browser)

2. On https://pastebin.com/ you copy and paste the command(s) or text that you want for your target vm -> Select _Create New Paste_ and on your site choose the _raw_ option to remove any html.

3. Run a Powershell instance and enter the command `Invoke-WebRequest -Uri "pastebinURL" -OutFile filename.txt`

4. This will create a .txt file with the command(s) in the `C:\Users\(yourUserName)` open your txt file and in an **Admin Instance of Powershell** copy and paste the command, then press enter.


PasteBin.com link:

* [https://pastebin.com/raw/ZJzvEmnN](https://pastebin.com/raw/ZJzvEmnN)

Install Chrome command Powershell:

```$LocalTempDir = $env:TEMP; $ChromeInstaller = "ChromeInstaller.exe"; (new-object System.Net.WebClient).DownloadFile('http://dl.google.com/chrome/install/375.126/chrome_installer.exe', "$LocalTempDir\$ChromeInstaller"); & "$LocalTempDir\$ChromeInstaller" /silent /install; $Process2Monitor = "ChromeInstaller"; Do { $ProcessesFound = Get-Process | ?{$Process2Monitor -contains $_.Name} | Select-Object -ExpandProperty Name; If ($ProcessesFound) { "Still running: $($ProcessesFound -join ', ')" | Write-Host; Start-Sleep -Seconds 2 } else { rm "$LocalTempDir\$ChromeInstaller" -ErrorAction SilentlyContinue -Verbose } } Until (!$ProcessesFound)```

