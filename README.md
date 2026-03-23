# BlazeDemo — performance (Maven + JMeter)

Teste de carga no [BlazeDemo](https://www.blazedemo.com) com [jmeter-maven-plugin](https://github.com/jmeter-maven-plugin/jmeter-maven-plugin/wiki). Plano: `src/test/jmeter/blazedemo-purchase.jmx`. JMeter é baixado pelo plugin (5.6.x).

**Referência de critério:** ~250 req/s, p90 &lt; 2 s. O plano usa Constant Throughput Timer (~15 000 amostras/min); o resultado real depende do servidor.

## Pré-requisitos

- JDK **8–17** (o plugin 3.8.0 não documenta JDK 21+).
- `mvnw.cmd` / `./mvnw` (wrapper incluído) ou Maven 3.9+.

## Estrutura

| Caminho | Uso |
|---------|-----|
| `pom.xml` | Plugin JMeter, propriedades `jmeter.*` |
| `src/test/jmeter/*.jmx` | Planos |
| `target/jmeter/` | JTL/CSV, logs, relatórios |

## Comandos

Smoke (padrão: 10 threads, 60 s):

```powershell
cd C:\Users\anabe\test-performance-qa
.\mvnw.cmd clean verify
```

Carga longa (40 threads, 300 s, ramp 120 s):

```powershell
.\mvnw.cmd clean verify -Pload-test
```

Overrides:

```powershell
.\mvnw.cmd clean verify -Djmeter.durationSec=120 -Djmeter.threads=20
```

GUI JMeter: `.\mvnw.cmd jmeter:configure jmeter:gui`

**JMeter instalado:** `jmeter.bat -n -t .\src\test\jmeter\blazedemo-purchase.jmx -Jthreads=40 -Jrampup=120 -JdurationSec=300 -l .\results\load.jtl -e -o .\results\html-report-load`

Outras props do `.jmx` (`fromPort`, `flight`, …): `<propertiesUser>` no `pom` ou `src/test/jmeter/user.properties` ([wiki](https://github.com/jmeter-maven-plugin/jmeter-maven-plugin/wiki/Modifying-Properties)).

## Fluxo do plano

`GET /index.php` → `POST /reserve.php` → `POST /purchase.php` → `POST /confirmation.php` (defaults Boston–London, voo 43; assertions em 200 e texto HTML).

**Pico:** desative o Constant Throughput Timer no plano e suba threads/ramp-up.

Preencha métricas (throughput, p90, erros) após cada execução, a partir do relatório em `target/jmeter/` ou do HTML gerado manualmente em `results/`.

Site público: latência variável; use carga moderada. `target/` e `results/` estão no `.gitignore`.
