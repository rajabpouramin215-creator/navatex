name: NAVATEX AI TRADER - Windows Desktop Build

on:
  workflow_dispatch:
  push:
    paths:
      - ".github/workflows/navatex-windows.yml"

permissions:
  contents: write

jobs:
  build-windows:
    runs-on: windows-latest
    timeout-minutes: 45
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "24.22.3"

      - name: Restore NAVATEX and prepare desktop app
        shell: pwsh
        run: |
          $ErrorActionPreference = 'Stop'

          $encodedHtml = @'
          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
          r/9vcdnMSa4kAQA=
          '@
          $compressedBytes = [Convert]::FromBase64String(($encodedHtml -replace '\s', ''))
          $inputStream = [System.IO.MemoryStream]::new($compressedBytes)
          $gzipStream = [System.IO.Compression.GZipStream]::new($inputStream, [System.IO.Compression.CompressionMode]::Decompress)
          $outputStream = [System.IO.MemoryStream]::new()
          try {
            $gzipStream.CopyTo($outputStream)
            $html = [System.Text.Encoding]::UTF8.GetString($outputStream.ToArray())
          } finally {
            $gzipStream.Dispose()
            $inputStream.Dispose()
            $outputStream.Dispose()
          }

          if ($html -notmatch '<title>NAVATEX AI TRADER 5\.4\.5') {
            throw 'Embedded NAVATEX source failed the 5.4.5 version check.'
          }
          $fetchCount = [regex]::Matches($html, '\bfetch\s*\(').Count
          if ($fetchCount -ne 4) {
            throw "Unexpected NAVATEX source: expected 4 market fetch calls, found $fetchCount."
          }
          $html = [regex]::Replace($html, '\bfetch\s*\(', 'window.marketBridge.fetch(')
          [System.IO.File]::WriteAllText('index.html', $html, [System.Text.UTF8Encoding]::new($false))

          $package = @'
          {
            "name": "navatex-ai-trader-desktop",
            "version": "5.4.5",
            "description": "NAVATEX AI TRADER Windows desktop application",
            "main": "main.js",
            "author": "NAVATEX",
            "scripts": { "dist": "electron-builder --win nsis --x64 --publish never" },
            "devDependencies": { "electron": "45.5.0", "electron-builder": "26.18.1" },
            "build": {
              "appId": "com.navatex.aitrader",
              "productName": "NAVATEX AI TRADER",
              "directories": { "output": "release" },
              "files": ["main.js", "preload.js", "index.html", "package.json"],
              "win": { "target": "nsis", "requestedExecutionLevel": "asInvoker", "signAndEditExecutable": false },
              "nsis": {
                "oneClick": false,
                "allowToChangeInstallationDirectory": true,
                "createDesktopShortcut": true,
                "createStartMenuShortcut": true,
                "shortcutName": "NAVATEX AI TRADER"
              }
            }
          }
          '@
          [System.IO.File]::WriteAllText('package.json', $package, [System.Text.UTF8Encoding]::new($false))

          $main = @'
          const { app, BrowserWindow, ipcMain, net } = require('electron');
          const path = require('path');
          const ALLOWED_HOSTS = new Set([
            'data-api.binance.vision', 'api.binance.com',
            'www.okx.com', 'api.bybit.com', 'api.kucoin.com'
          ]);

          ipcMain.handle('market-data-request', async (_event, rawUrl) => {
            let timer;
            try {
              const url = new URL(String(rawUrl));
              if (url.protocol !== 'https:' || !ALLOWED_HOSTS.has(url.hostname) || url.username || url.password) {
                throw new Error('Market-data host is not approved.');
              }
              const controller = new AbortController();
              timer = setTimeout(() => controller.abort(), 15000);
              const response = await net.fetch(url.href, {
                method: 'GET',
                headers: { Accept: 'application/json' },
                signal: controller.signal
              });
              const raw = await response.text();
              let body;
              try { body = JSON.parse(raw); }
              catch { throw new Error('Market API returned non-JSON data (HTTP ' + response.status + ').'); }
              return {
                ok: response.ok,
                status: response.status,
                statusText: response.statusText || '',
                body,
                error: response.ok ? '' : ('HTTP ' + response.status + ' ' + response.statusText)
              };
            } catch (error) {
              const message = error && error.name === 'AbortError'
                ? 'Market request timed out after 15 seconds'
                : String(error && error.message || error);
              return { ok: false, status: 0, statusText: message, body: null, error: message };
            } finally {
              if (timer) clearTimeout(timer);
            }
          });

          function createWindow() {
            const win = new BrowserWindow({
              width: 1440,
              height: 940,
              minWidth: 1050,
              minHeight: 680,
              autoHideMenuBar: true,
              backgroundColor: '#080e19',
              webPreferences: {
                preload: path.join(__dirname, 'preload.js'),
                contextIsolation: true,
                nodeIntegration: false,
                sandbox: true
              }
            });
            win.loadFile(path.join(__dirname, 'index.html'));
            win.webContents.setWindowOpenHandler(() => ({ action: 'deny' }));
            win.webContents.on('will-navigate', (event, target) => {
              if (!target.startsWith('file://')) event.preventDefault();
            });
          }

          app.whenReady().then(() => {
            app.setAppUserModelId('com.navatex.aitrader');
            createWindow();
            app.on('activate', () => {
              if (BrowserWindow.getAllWindows().length === 0) createWindow();
            });
          });
          app.on('window-all-closed', () => {
            if (process.platform !== 'darwin') app.quit();
          });
          '@
          [System.IO.File]::WriteAllText('main.js', $main, [System.Text.UTF8Encoding]::new($false))

          $preload = @'
          const { contextBridge, ipcRenderer } = require('electron');
          contextBridge.exposeInMainWorld('marketBridge', Object.freeze({
            fetch: async (url) => {
              const result = await ipcRenderer.invoke('market-data-request', String(url));
              return {
                ok: Boolean(result && result.ok),
                status: Number(result && result.status || 0),
                statusText: String(result && (result.statusText || result.error) || ''),
                json: async () => {
                  if (result && result.error && result.body == null) throw new Error(result.error);
                  return result ? result.body : null;
                }
              };
            }
          }));
          '@
          [System.IO.File]::WriteAllText('preload.js', $preload, [System.Text.UTF8Encoding]::new($false))
          Write-Host 'NAVATEX 5.4.5 desktop files prepared.' -ForegroundColor Green

      - name: Install dependencies
        run: npm install --no-audit --no-fund

      - name: Build Windows installer
        run: npm run dist

      - name: Upload installer artifact
        uses: actions/upload-artifact@v4
        with:
          name: NAVATEX-AI-TRADER-Windows-Installer
          path: release/*.exe
          if-no-files-found: error
          retention-days: 30

      - name: Publish installer release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: navatex-desktop-${{ github.run_number }}
          name: NAVATEX AI TRADER Windows Build ${{ github.run_number }}
          body: |
            NAVATEX AI TRADER 5.4.5 Windows installer.
            Public market-data endpoints only. No exchange account, API key, or real-money trading is enabled.
          files: release/*.exe
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
