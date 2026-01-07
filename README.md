# Sending Windows Events to Elastic via OpenTelemetry Collector

This guide covers installing and configuring the OpenTelemetry Collector on Windows to forward Windows Event Logs to Elastic Cloud.

## Prerequisites

- Windows Server or Workstation
- Chocolatey package manager installed
- Elastic Cloud deployment with OTLP endpoint and API key

## Why Contrib?

The **standard OpenTelemetry Collector (`otelcol`) does not include the Windows Event Log receiver**. You must use the **contrib distribution** (`otelcol-contrib`) which includes the `windowseventlogreceiver`.

Even with contrib, nothing is collected by default - you must explicitly configure which Windows Event Log channels to collect.

## Installation via Chocolatey

```powershell
choco install opentelemetry-collector-contrib
```

This installs:
- Binary: `C:\Program Files\OpenTelemetry Collector\otelcol-contrib.exe`
- Config: `C:\Program Files\OpenTelemetry Collector\config.yaml`
- Windows Service: `otelcol-contrib`

## Configuration

Replace the default config at `C:\Program Files\OpenTelemetry Collector\config.yaml` with the contents of `config.yaml` in this repo.

Update these values before deploying:
- `exporters.otlp/elastic.endpoint` - Your Elastic Cloud OTLP endpoint
- `exporters.otlp/elastic.headers.Authorization` - Your API key (format: `ApiKey YOUR_KEY`)
- `processors.resource.attributes` - Adjust `service.name` and `deployment.environment` as needed

### Key Configuration Elements

**Receivers** - Collects from three Windows Event Log channels:
- `Application` - Application events
- `System` - System events
- `Security` - Security audit events (can be very chatty on domain controllers)

**Processors**:
- `resource` - Adds service metadata attributes
- `transform/logs-streams` - Sets `elasticsearch.index` attribute for Elastic data stream routing
- `batch` - Batches logs before export for efficiency

**Exporters**:
- `otlp/elastic` - Sends to Elastic Cloud via OTLP
- `debug` - Outputs to console for troubleshooting (remove in production)

## Service Management

### Validate config before starting
```powershell
& "C:\Program Files\OpenTelemetry Collector\otelcol-contrib.exe" validate --config "C:\Program Files\OpenTelemetry Collector\config.yaml"
```

### Start/Stop/Restart service
```powershell
Start-Service otelcol-contrib
Stop-Service otelcol-contrib
Restart-Service otelcol-contrib
```

### Check service status
```powershell
Get-Service otelcol-contrib
```

### Force kill if service hangs
```powershell
Stop-Process -Name "otelcol-contrib" -Force
# or
taskkill /F /IM otelcol-contrib.exe
```

### View service logs
```powershell
Get-EventLog -LogName Application -Source otelcol-contrib -Newest 20
```

## Troubleshooting

1. **Service won't start** - Run the validate command to check for YAML syntax errors
2. **No data in Elastic** - Verify the `debug` exporter output shows logs being collected
3. **Auth errors** - Check the Authorization header format (try `Bearer` vs `ApiKey`)
4. **High volume** - Consider removing the Security channel initially, especially on domain controllers

## Alternative Installation Methods

### MSI Installer
```powershell
msiexec /i "https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.116.0/otelcol-contrib_0.116.0_windows_x64.msi"
```

### Manual Install
```powershell
# Download
Invoke-WebRequest -Uri "https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.116.0/otelcol-contrib_0.116.0_windows_amd64.tar.gz" -OutFile "otelcol-contrib.tar.gz"

# Extract
tar -xvzf otelcol-contrib.tar.gz -C C:\otel

# Register as service
sc.exe create otelcol-contrib displayname=otelcol-contrib start=delayed-auto binPath="C:\otel\otelcol-contrib.exe --config C:\otel\config.yaml"
```

## References

- [OpenTelemetry Collector Contrib Releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases)
- [Windows Event Log Receiver Documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/windowseventlogreceiver)
- [Elastic OTLP Ingestion](https://www.elastic.co/docs/current/serverless/observability/apm-send-data-to-elastic#apm-otlp-protocol)
