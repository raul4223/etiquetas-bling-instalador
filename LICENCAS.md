# Licenças de terceiros

## SumatraPDF 3.6.1

- **Licença:** GNU General Public License v3.0 (GPLv3)
- **Como é usado:** incluído em `EtiquetasBling.exe` como um programa executável separado (`SumatraPDF.exe`) e executado por linha de comando para impressão silenciosa de arquivos PDF, sem ligação (linking) ao código Python do aplicativo.
- **Código-fonte da versão 3.6.1:** https://github.com/sumatrapdfreader/sumatrapdf/tree/3.6.1rel
- **Distribuição oficial:** https://www.sumatrapdfreader.org/dl/rel/3.6.1/SumatraPDF-3.6.1-64.zip
- **SHA-256 do ZIP oficial:** `98b33a518d42986856d225064b0cd2d3643ecf78cbf84ab873d26cc51877a544`
- **SHA-256 do executável (`SumatraPDF-3.6.1-64.exe`):** `719f689b34f47be8ca105ce8484948474dafde0e106bab599e4a89326070c3d0`

## Bibliotecas Python e runtime

| Pacote | Versão | Uso | Licença |
|---|---|---|---|
| Python | 3.13 | Runtime empacotado | PSF-2.0 |
| `requests` | 2.34.2 | Chamadas HTTP à API v3 do Bling | Apache-2.0 |
| `keyring` | 25.7.0 | Cofre de Credenciais do Windows / Chaves do Mac | MIT |
| `pypdf` | 7.4.2 | Leitura e junção de PDFs | BSD-3-Clause |
| `tzdata` | 2026.6 | Fuso horário `America/Sao_Paulo` | Apache-2.0 (dados IANA de domínio público) |
| `pystray` | 0.19.5 (Windows) | Ícone na bandeja do sistema | LGPL-3.0-or-later |
| `Pillow` | 13.0.0 (Windows) | Ícone da bandeja e geração de `icone.ico` | MIT-CMU |
| `pywin32` | 312 (Windows) | Fila de impressão, mutex e integração Windows | PSF-2.0 |
| `pytest` | 9.2.0 (dev) | Testes automatizados | MIT |
| `pyinstaller` | 6.22.3 (build Windows) | Empacotamento do `.exe` | GPL-2.0-or-later com exceção de bootloader |
