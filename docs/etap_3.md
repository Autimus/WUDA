# Zadanie: Podstawy OpenTelemetry. Metryki, trace'y i monitoring aplikacji Polls

## Kontekst

Macie już aplikację Django (`polls`) uruchamianą przez **gunicorn**, pipeline CI/CD, który
buduje obraz do GitHub Container Registry, oraz deploy na Kubernetes (`poll-app-chart`).

Aplikacja działa, ale **nie wiecie, jak działa**: ile ma ruchu, jak szybko odpowiada,
ile requestów kończy się błędem, czy ktoś w ogóle głosuje.

Celem tego etapu jest **poznanie podstaw OpenTelemetry (OTel)**:

1. dodać OpenTelemetry do aplikacji,
2. zdefiniować własne metryki,
3. wysłać zebrane dane do OpenTelemetry Collectora,
4. **wyświetlić je** w Grafanie (metryki) i w Jaegerze (trace'y),
5. ustawić proste alerty (opcjonalne)

---

## Wymagania prowadzącego (to podlega ocenie)

1. **Monitoring**: narzędzie, które śledzi stan aplikacji.
2. **Logi & Metryki**: **własny moduł w kodzie aplikacji**, który zbiera i wysyła dane
   obserwacyjne, oraz **zdefiniowane przez was własne metryki**.

---

## Architektura

```
 aplikacja Django (gunicorn + wasz moduł OTel)
            │
            │ OTLP
            ▼
   OpenTelemetry Collector
      │ metryki (OTLP)     │ trace'y (OTLP)
      ▼                    ▼
  Prometheus             Jaeger
  (przechowuje metryki)  (przechowuje trace'y)
      │                    │
      └──────► Grafana ◄───┘ ──► dashboard + alerty
```

Wszystkie dane płyną w jednym kierunku, wypychane protokołem OTLP. Collector niczego nie
przechowuje, tylko odbiera, przetwarza i przekazuje dane dalej. Grafana też niczego nie
przechowuje, tylko odpytuje Prometheusa i Jaegera. Dlatego potrzebne są oba te systemy:
Prometheus jako baza metryk, Jaeger jako baza trace'ów.

**Gdzie to uruchomić?** Collector, Prometheus, Jaeger i Grafana mogą działać jako
**kontenery Docker poza klastrem Kubernetes** (`docker compose`).

Jeśli aplikacja działa w klastrze, a Collector w Dockerze, aplikacja musi wysyłać OTLP na
adres hosta (np. dla minikube `host.minikube.internal`, dla kind IP bramy sieci Dockera).
Sprawdźcie z poda, że ten adres jest osiągalny. Na start możecie też uruchomić całość
(aplikacja + monitoring) lokalnie w jednym `docker compose`.

## Etapy pracy

### 1. Przygotowanie

- Dodajcie do `requirements.txt`:
  `opentelemetry-sdk`, `opentelemetry-exporter-otlp`,
  `opentelemetry-instrumentation-django`, `opentelemetry-instrumentation-psycopg`,
  `opentelemetry-instrumentation-logging`.
- Uruchomcie gotowy szkielet stosu monitoringu z katalogu [`monitoring/`](monitoring/):

  ```
  monitoring/
  ├── docker-compose.yaml                 # Collector, Prometheus, Jaeger, Grafana
  ├── .env.example                        # hasło admina Grafany
  ├── otel-collector/config.yaml          # receivers -> processors -> exporters
  ├── prometheus/prometheus.yml           # odbiornik OTLP: które atrybuty mają być etykietami
  └── grafana/
      ├── datasources.yaml                # Prometheus + Jaeger dodane automatycznie
      ├── dashboards.yaml                 # ładuje każdy *.json z tego katalogu
      └── smoke-test-dashboard.json       # wykres danych z testu dymnego
  ```

  ```bash
  cd monitoring
  cp .env.example .env          # ustawcie hasło do Grafany
  docker compose up -d
  ```

  | Usługa | Adres |
  |---|---|
  | Grafana | <http://localhost:3000> (login `admin`, hasło z `.env`) |
  | Prometheus | <http://localhost:9090> |
  | Jaeger UI | <http://localhost:16686> |
  | OTLP, czyli tu wysyła dane aplikacja | `localhost:4317` (gRPC), `localhost:4318` (HTTP) |

- **Smoke test, zanim dotkniecie kodu aplikacji.** Wygenerujcie sztuczne dane narzędziem
  `telemetrygen`:

  ```bash
  docker compose --profile smoke run --rm telemetrygen-traces
  docker compose --profile smoke run --rm telemetrygen-metrics
  ```

  Sprawdźcie w Grafanie dashboard **Dashboards → Polls → Smoke test (telemetrygen)**:
  powinien pokazywać wykres metryki `gen` i listę trace'ów serwisu `smoke-test`. Jeśli tak, stos działa.
- Podłączcie aplikację do stosu. Opcje są opisane w komentarzu `TODO` na końcu
  `docker-compose.yaml`. W każdej z nich ustawcie zmienne:

  | Zmienna | Wartość | Po co |
  |---|---|---|
  | `OTEL_SERVICE_NAME` | `polls` | nazwa serwisu w Jaegerze i etykieta `service_name` w Prometheusie |
  | `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://otel-collector:4317` (w sieci dockera) | adres Collectora |
  | `OTEL_SEMCONV_STABILITY_OPT_IN` | `http` | nowe, stabilne nazwy metryk HTTP (`http_server_request_duration_seconds`) |

### 2. Moduł telemetrii w aplikacji

Utwórzcie moduł, np. `mysite/telemetry.py`, z funkcją `init_telemetry()`, która:

- tworzy `Resource` z `service.name` (np. `polls`) i `service.version`,
- konfiguruje **TracerProvider** z eksporterem OTLP,
- konfiguruje **MeterProvider** z eksporterem OTLP (`PeriodicExportingMetricReader`),
- włącza instrumentację automatyczną: `DjangoInstrumentor`, `PsycopgInstrumentor`,
  `LoggingInstrumentor` (ta ostatnia dopisuje `trace_id` do logów),
- adres Collectora bierze ze zmiennej środowiskowej `OTEL_EXPORTER_OTLP_ENDPOINT`.

**Uwaga na gunicorn.** Gunicorn tworzy procesy-workery przez `fork()`. Telemetrię trzeba
inicjalizować **w każdym workerze**, inaczej dane nie zostaną wysłane. Użyjcie hooka
`post_fork` i zmieńcie `CMD` w Dockerfile na `gunicorn -c gunicorn.conf.py mysite.wsgi:application`:

```python
# gunicorn.conf.py
bind = "0.0.0.0:8000"
workers = 2

def post_fork(server, worker):
    from mysite.telemetry import init_telemetry
    init_telemetry()
```

Po tym kroku, bez pisania żadnych własnych metryk, powinniście już widzieć w Jaegerze
trace'y requestów razem z zapytaniami SQL.

### 3. Własne metryki i span

Zdefiniujcie **co najmniej 3 własne metryki**, w tym **co najmniej 2 różne typy**
(Counter / Histogram / Gauge). Przykładowe propozycje:

| Metryka | Typ | `unit` | Nazwa w Prometheusie | Gdzie w kodzie |
|---|---|---|---|---|
| `polls.votes`: liczba oddanych głosów (atrybut `question_id`) | Counter | `{vote}` | `polls_votes_total` | `views.vote`, po `save()` |
| `polls.vote.errors`: głos bez wybranej odpowiedzi | Counter | `{error}` | `polls_vote_errors_total` | `views.vote`, gałąź `except` |
| `polls.vote.duration`: czas obsługi głosu | Histogram | `s` | `polls_vote_duration_seconds_*` | `views.vote` |
| `polls.questions`: liczba pytań w bazie | ObservableGauge | `{question}` | `polls_questions` | callback z `Question.objects.count()` |

Każda metryka ma mieć `description` i `unit`.

Dodajcie też **jeden własny span**, np. wokół zapisu głosu:

```python
with tracer.start_as_current_span("vote.save") as span:
    span.set_attribute("poll.question_id", question.id)
    ...
```

i sprawdźcie w Jaegerze, że pojawia się on pod spanem HTTP.

### 4. Logi

- Skonfigurujcie `LOGGING` w `settings.py` tak, żeby logi szły na stdout i zawierały
  `trace_id`.
- Dodajcie logi w widoku `vote` (`INFO` przy oddanym głosie, `WARNING` przy błędzie).
- Sprawdźcie: weźcie `trace_id` z logu (`docker logs` / `kubectl logs`) i znajdźcie ten
  trace w Jaegerze.

### 5. OpenTelemetry Collector

Szkielet w `monitoring/otel-collector/config.yaml` już działa. Waszym zadaniem jest go
**zrozumieć i rozszerzyć**:

- dodajcie procesor `memory_limiter` ,
- przełączcie `debug` na `verbosity: detailed`, wyślijcie jeden request do aplikacji
  i znajdźcie w logach Collectora swój span i swoje metryki.

### 6. Grafana: wyświetlenie danych

- Data source'y **Prometheus** i **Jaeger** są już dodane przez provisioning
  (`monitoring/grafana/datasources.yaml`).
- W **Dashboards → Polls** jest dashboard **„Smoke test (telemetrygen)”**. Pokazuje on
  dane z testu dymnego: metrykę `gen` z Prometheusa i trace'y z Jaegera. Potraktujcie go
  jako wzór. Otwórzcie edycję paneli (**Edit**) i zobaczcie, jak zbudowane są zapytania.
- **Zbudujcie własny dashboard dla aplikacji Polls** z panelami:
  1. liczba requestów na sekundę,
  2. odsetek błędów (odpowiedzi 5xx),
  3. czas odpowiedzi p95 (`histogram_quantile`),
  4. **wasze własne metryki** (np. głosy w czasie, błędy głosowania, liczba pytań).
- Wyeksportujcie dashboard (**Share → Export → Save to file**) i zapiszcie go w
  `monitoring/grafana/` jako nowy plik `*.json`. Po restarcie Grafany załaduje się
  automatycznie.
- W **Explore → Jaeger** obejrzyjcie trace wybranego requestu.

### 8. Alerty (opcjonalne jako bonus do łatwiejszego uzyskania maksa)

Skonfigurujcie w Grafanie (Grafana Alerting) **co najmniej 2 alerty**, np.:

| Alert | Warunek |
|---|---|
| Aplikacja nie działa | brak danych z aplikacji przez > 2 min |
| Dużo błędów | odsetek odpowiedzi 5xx > 5% przez 5 min |
| (opcjonalnie) | wolne odpowiedzi: p95 > 500 ms |

- Ustawcie kanał powiadomień ( e-mail…). Nie commitujcie URL-a webhooka do repo.
- Dla testów Wywołajcie alert celowo (np. zatrzymajcie aplikację)

### 9. Test

Napiszcie prosty skrypt generujący ruch (np. `curl` w pętli), który: otwiera listę pytań,
głosuje poprawnie, głosuje bez wyboru odpowiedzi i wchodzi na nieistniejący URL.
Puśćcie go i sprawdźcie, że dane widać w Prometheusie, Grafanie i Jaegerze.

---

## Co oddajecie

1. Kod: `mysite/telemetry.py`, własne metryki i span, `gunicorn.conf.py`, zmiany
   w `settings.py`, `requirements.txt`, `Dockerfile`.
2. Uzupełniony katalog `monitoring/` (rozszerzona konfiguracja Collectora, podłączona aplikacja).
3. Dashboard Grafany (JSON) i skrypt generujący ruch.
4. W README sekcja **„Monitoring”**:
   - jak uruchomić,
   - lista własnych metryk: nazwa, typ, co mierzy i po co,
   - zrzuty ekranu: dashboard pod ruchem, trace w Jaegerze (z waszym spanem), powiadomienie
     z alertu. (Jeżeli to zrobicie oczywiście)


## Przydatne materiały

- OpenTelemetry Python (start): <https://opentelemetry.io/docs/languages/python/getting-started/>
- Metryki w Pythonie (Counter, Histogram, Gauge): <https://opentelemetry.io/docs/languages/python/instrumentation/>
- Instrumentacja Django: <https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/django/django.html>
- Gunicorn i OTel (`fork`): <https://opentelemetry-python.readthedocs.io/en/latest/examples/fork-process-model/README.html>
- Konfiguracja Collectora: <https://opentelemetry.io/docs/collector/configuration/>
- Jaeger: <https://www.jaegertracing.io/docs/latest/getting-started/>
- telemetrygen (generator danych testowych): <https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/cmd/telemetrygen>
