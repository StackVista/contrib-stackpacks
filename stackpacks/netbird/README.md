# NetBird

Independently maintained community monitoring for the split management, signal and relay services on Kubernetes. One dashboard covers connected peers, scrape health, relay traffic and reconnections. Management, signal and relay pods have a NetBird metrics tab and a per-pod scrape health monitor. Two namespace monitors report unhealthy scrapes and sustained signal errors.

Maintainer: @LukaszMarchewka

## Installation

1. Install Kubernetes topology and configure the agent and NetBird chart using the [collection guide](resources/configuration.md). The integration uses the Kubernetes namespace identity, with one NetBird installation per namespace. It requires read access to metric endpoints and Kubernetes discovery. It needs no NetBird API token.
2. Package and upload from the repository root with a user authorized to manage StackPacks:

   ```sh
   sts stackpack package --directory stackpacks/netbird
   sts stackpack upload --file netbird-0.1.0.sts
   sts stackpack install --name netbird
   ```

3. Open **Dashboards → NetBird** and choose the installation. The scrape health chart shows the lowest `up` value among discovered targets for each service.

## Tested with

The StackPack was tested on a live SUSE Observability installation with the split NetBird services on Kubernetes. Metric names were checked against the [NetBird v0.82.1 dashboards](https://github.com/netbirdio/netbird/tree/v0.82.1/infrastructure_files/observability/grafana/dashboards). Combined-server deployments require separate verification of metric names and target labels.

## Removal

Uninstall the NetBird StackPack instance in the SUSE Observability UI. Remove its extra image from Helm values if configured. Keep collectors shared with other integrations.
