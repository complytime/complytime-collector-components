# `proofwatch` instrumentation kit

> [!WARNING]
> **Retired — pending repository archival.** ProofWatch is part of an experimental
> project that was never used in production and has no planned future development.
> It is no longer maintained or supported and will receive no further security
> updates. Do not adopt this Go module for production use. The documentation below
> is retained for historical reference.

## Overview

Proofwatch captures, normalizes, and emits formatted compliance-data logs using the OpenTelemetry format (OTLP).

## Usage

Proofwatch is an OpenTelemetry instrumentation library that enable applications to log compliance evidence and policy evaluation events using OpenTelemetry's structured logging format.

> **Note:** Proofwatch is commonly used with the Beacon Collector for processing and export of compliance evidence logs.

### Example Code Snippet

```go
import (
    "context"
    "log"
    
    "go.opentelemetry.io/otel/log"
    "github.com/complytime/complybeacon/proofwatch"
)

// Create a new ProofWatch instance
pw, err := proofwatch.NewProofWatch()
if err != nil {
    log.Fatal(err)
}

// Create evidence (example with GemaraEvidence)
evidence := proofwatch.GemaraEvidence{
    // ... populate evidence fields
}

// Log evidence with default severity
err = pw.Log(ctx, evidence)
if err != nil {
    return fmt.Errorf("error logging evidence: %w", err)
}

// Or log with specific severity
err = pw.LogWithSeverity(ctx, evidence, olog.SeverityWarn)
```

> Review guidelines for writing tests in the [DEVELOPMENT.md](https://github.com/complytime/complybeacon/blob/main/docs/DEVELOPMENT.md).
