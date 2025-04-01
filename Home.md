# 📡 Serial Communication Library in C

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://github.com/seu-usuario/serial-lib-c/actions/workflows/cmake.yml/badge.svg)](https://github.com/seu-usuario/serial-lib-c/actions)

Uma biblioteca em C para comunicação serial (UART) com suporte a configurações personalizadas e operações assíncronas via threads.

## ✨ Features
- Configuração flexível (baud rate, paridade, bits de dados, etc.)
- Leitura/escrita simultânea usando threads
- Compatível com Linux (termios)

## 🚀 Quick Start
### Pré-requisitos
- GCC
- Linux (ou WSL)
- Dispositivo serial (ex: Arduino, ESP32)

### Compilação
```bash
git clone https://github.com/Ilx159/Serial_Lib.git
cd Serial-Lib
make