# Zabbix Reporting Pipeline

![Zabbix Reporting Pipeline: capa ilustrativa de dados e automação](docs/images/cover.png)

[![CI](https://github.com/CelsoKaiqueSil/zabbix-reporting-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/CelsoKaiqueSil/zabbix-reporting-pipeline/actions/workflows/ci.yml)

**Métricas de monitoramento com contexto e rastreabilidade.** Classificação de
CPU, memória e tráfego, análise de picos e geração de relatórios Excel.

[Baixar Excel de exemplo](docs/examples/zabbix_report.xlsx) ·
[Executar](#executar) ·
[Proteção somente leitura](src/zabbix_reporting/readonly.py) ·
[Limites da demonstração](#limites-da-demonstração)

## Resultado em uma leitura

![Série sintética com identificação dos picos](docs/images/preview.png)

<sub>Imagem gerada em Python com dados fictícios: 14 amostras, 2 hosts e 7 séries. A CPU de edge-a teve pico de 81 às 10:00 UTC, com duas ocorrências.</sub>

A demonstração começa em CSV e funciona sem credenciais. A coluna opcional
`unit` declara a unidade; quando ausente, permanece `unspecified`.

## O que o projeto demonstra

- classificação de CPU, memória e tráfego;
- tratamento especial de nomes ambíguos, como `Processor: Memory utilization`;
- cálculo de média, máximo, primeira data/hora do pico e recorrência do pico;
- processamento reproduzível e geração de planilhas por camada;
- indicação de ausência de dados sem substituir valores ausentes por zero;
- bloqueio de métodos de escrita do Zabbix;
- testes automatizados para regras críticas.

## Arquitetura

```mermaid
flowchart LR
    A["API Zabbix<br>somente leitura"] --> B["Coleta em lotes"]
    B --> C["Normalização"]
    C --> D["Classificação de métricas"]
    D --> E["Picos e agregações"]
    E --> F["Validação"]
    F --> G["Excel auditável"]
```

O exemplo público começa em um CSV que representa a resposta já coletada da API.
Assim, qualquer pessoa pode executar o pipeline sem acesso a um ambiente Zabbix.

## Executar

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
python -m pip install -e ".[dev]"
zabbix-report --input data/sample_metrics.csv --output output/zabbix_report.xlsx
pytest -q
```

O arquivo gerado contém as páginas `Resumo`, `Picos`, `CPU`, `Memória`,
`Tráfego`, `Controle` e `Rejeitados`.

No Windows PowerShell: `.\.venv\Scripts\Activate.ps1` em lugar de `source`.
Sem ativação: `.\.venv\Scripts\python.exe -m zabbix_reporting.pipeline`.
Para testar, use o mesmo Python com `-m pytest`.
`python scripts/validate_exports.py` confere o XLSX e `python scripts/preview.py`
regenera a imagem. Uma entrada vazia ainda gera o controle e as abas com cabeçalho.

## Limites da demonstração

- O comando começa no CSV e não faz uma coleta real. Nenhuma credencial é necessária.
- A lista de métodos permitidos protege a integração: só leitura.
- Datas inválidas e números inválidos ou infinitos são rejeitados, com o motivo.
- As médias não são ponderadas pelo intervalo entre amostras. Séries irregulares pedem outro método.

## Segurança

- `.env` e arquivos de saída não são versionados;
- o token do exemplo é apenas um placeholder;
- métodos como `host.create`, `item.update` e `event.acknowledge` são bloqueados;
- nomes de clientes, hosts, URLs e métricas do exemplo são fictícios;
- nenhum código de implantação ou configuração corporativa é publicado.

## Contexto profissional

O estudo de caso representa uma automação aplicada a relatórios recorrentes de
monitoramento, com foco em qualidade, rastreabilidade, leitura segura da API e
redução de consolidações manuais.
