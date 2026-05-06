# Web Automation Monitoring Case Study

Estudo técnico sobre automação assistida de consultas em sistemas web. Este repositório não publica o robô real nem qualquer endpoint, credencial, regra interna ou fluxo de terceiros. O objetivo é documentar a arquitetura, os aprendizados e as decisões técnicas usadas em automações operacionais com Python.

## Problema

Processos operacionais muitas vezes dependem de consultas repetitivas em sistemas web. Quando essas consultas são feitas manualmente, surgem gargalos:

- alto tempo por registro;
- maior chance de erro humano;
- pouca rastreabilidade;
- dificuldade para retomar após falhas;
- ausência de histórico estruturado.

## Solução Técnica

A solução estudada usa um pipeline com:

- fila de registros a consultar;
- automação web controlada por Selenium;
- parser HTML com BeautifulSoup;
- armazenamento de histórico em JSON/SQLite;
- logs rotativos;
- controle de sessão;
- watchdog para recuperação de falhas;
- interface desktop para operação assistida.

## Arquitetura

```text
Entrada de registros
        |
        v
Fila de processamento
        |
        v
Automador Selenium
        |
        v
Parser de resultado
        |
        v
Normalização dos dados
        |
        +--> Histórico
        +--> Logs
        +--> Interface operacional
```

## Componentes

### Interface Operacional

Permite acompanhar status, iniciar/pausar execução, visualizar logs, carregar entradas e exportar resultados.

### Motor de Automação

Controla o navegador, autenticação de sessão, navegação, preenchimento de campos e leitura de resposta.

### Camada de Resiliência

Inclui timeouts, retentativas, reinicialização controlada do driver e registro de erros.

### Observabilidade

Mantém logs rotativos, histórico de consultas e indicadores como processados, falhas, tempo médio e última execução.

## Stack

- Python
- Selenium
- BeautifulSoup
- Tkinter / PySide6
- Logging
- JSON / SQLite

## Cuidados de Privacidade

Este case study não contém:

- URLs reais;
- credenciais;
- nomes de sistemas de terceiros;
- dados pessoais;
- regras internas;
- chaves de API;
- código de bypass, evasão ou automação indevida.

## Aprendizados

- Automação web precisa de tolerância a falhas.
- Logs são parte essencial do produto, não detalhe técnico.
- Retomar processamento é tão importante quanto iniciar.
- Interface simples reduz erros de operação.
- Dados sensíveis devem ser substituídos por exemplos sintéticos antes de qualquer publicação.

## Próximos Passos

- Criar uma versão mockada com páginas HTML locais.
- Implementar testes com respostas simuladas.
- Adicionar diagrama visual da arquitetura.
- Publicar uma versão CLI sem dependência de sistema real.
