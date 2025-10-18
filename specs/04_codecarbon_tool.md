# Eco-Coder Spec: Carbon Estimation Tool

## 1. Overview

This document specifies the `CarbonEstimation` tool. This tool's purpose is to take performance metrics (CPU time, memory usage) and convert them into an estimated carbon footprint (CO2e). It will use the open-source `CodeCarbon` library for the core calculation.

## 2. Tool Definition (for Bedrock Agent)

-   **Tool Name**: `CarbonEstimation`
-   **Description**: "Estimates the carbon footprint (in grams of CO2 equivalent) based on runtime performance metrics and the geographic location of the data center."
-   **Input Schema**:
    ```json
    {
      "type": "object",
      "properties": {
        "cpu_time_seconds": { "type": "number" },
        "memory_usage_mb": { "type": "number" },
        "aws_region": { "type": "string", "default": "us-east-1" }
      },
      "required": ["cpu_time_seconds", "memory_usage_mb"]
    }
    ```
-   **Output Schema**:
    ```json
    {
      "type": "object",
      "properties": {
        "status": { "type": "string", "enum": ["succeeded", "failed"] },
        "co2e_grams": { "type": "number" },
        "energy_consumed_kwh": { "type": "number" },
        "error": { "type": "string" }
      }
    }
    ```

## 3. Lambda Function Implementation

-   **Runtime**: Python 3.11
-   **Handler**: `main.handler`
-   **Dependencies**: The Lambda deployment package must include the `codecarbon` library.

### Logic:

1.  **Receive Input**: The Lambda function receives `cpu_time_seconds`, `memory_usage_mb`, and an optional `aws_region`.
2.  **Instantiate CodeCarbon**: The function will use the `codecarbon` library in an "offline" or "manual" mode, as it's not tracking a live process but rather calculating from pre-collected data.
3.  **Map AWS Region to Provider**: The `aws_region` needs to be mapped to a cloud provider and region that CodeCarbon understands. The library maintains data on the carbon intensity of different grid locations.
4.  **Calculate Energy Consumption**:
    -   The core of the calculation relies on the Thermal Design Power (TDP) of the hardware. Since the exact hardware is unknown in a serverless context, we must use a reasonable proxy. We can assume a standard AWS EC2 instance type's CPU TDP (e.g., from an `m5.large` instance). This value should be a configurable constant.
    -   Energy consumed by CPU = `cpu_time_seconds` * (CPU Power Draw in kW)
    -   Energy consumed by Memory = `memory_usage_mb` * (Power per GB in kW) * `duration_seconds`
    -   Total Energy (kWh) = (Energy CPU + Energy Memory)
5.  **Calculate Carbon Emissions**:
    -   Use CodeCarbon's `EmissionsTracker` or its underlying modules to get the carbon intensity (gCO2e/kWh) for the specified `aws_region`.
    -   `co2e_grams` = `Total Energy (kWh)` * `Carbon Intensity (gCO2e/kWh)`
6.  **Return Response**: The function returns the calculated `co2e_grams` and `energy_consumed_kwh` to the Bedrock Agent.

### Example (Conceptual) Code:

```python
from codecarbon.external.geography import CloudMetadata
from codecarbon.emissions_tracker import track_emissions

# This is a simplified representation. The actual implementation will
# need to manually perform the calculations that the tracker usually automates.

def handler(event, context):
    cpu_time_seconds = event['cpu_time_seconds']
    memory_usage_mb = event['memory_usage_mb']
    aws_region = event.get('aws_region', 'us-east-1')

    # Constants for a proxy instance type (e.g., m5.large)
    CPU_TDP_W = 85  # Example TDP in Watts
    MEMORY_POWER_W_PER_GB = 0.375 # Example power draw per GB

    # 1. Calculate Energy
    cpu_energy_kwh = (cpu_time_seconds * CPU_TDP_W) / (3600 * 1000)
    # Assume the profiling ran for the same duration as the cpu_time
    memory_energy_kwh = (memory_usage_mb / 1024 * MEMORY_POWER_W_PER_GB * cpu_time_seconds) / (3600 * 1000)
    total_energy_kwh = cpu_energy_kwh + memory_energy_kwh

    # 2. Get Carbon Intensity
    # CodeCarbon has internal ways to get this. We might need to extract that logic.
    # For example, it might involve a lookup table or an API call to a service like WattTime.
    # Let's assume a lookup function exists.
    carbon_intensity_g_per_kwh = get_carbon_intensity(aws_region) # e.g., 370.5 gCO2/kWh for us-east-1

    # 3. Calculate CO2e
    co2e_grams = total_energy_kwh * carbon_intensity_g_per_kwh

    return {
        "status": "succeeded",
        "co2e_grams": co2e_grams,
        "energy_consumed_kwh": total_energy_kwh
    }

def get_carbon_intensity(region):
    # This function would contain the logic to query CodeCarbon's data
    # or a cached version of it.
    # ...
    return 370.5 # Placeholder
```

### IAM Permissions:

-   `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` (for logging)
-   No other AWS service permissions are strictly required unless fetching real-time carbon intensity data from an external API.
