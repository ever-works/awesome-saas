## Overview

Zipline runs GitHub Actions jobs on hosted Linux x86-64 machines. The workflow stays on GitHub and only the `runs-on` label of a job changes.

## Features

- Nine sizes from 2 to 64 vCPU, with Ubuntu 24.04 or 26.04 and Docker
- A new virtual machine for every job, deleted when the job ends
- Live logs, and the cost of each job, repository and workflow
- CLI with JSON output to list failed runs, search logs and rerun failed jobs

## Pricing

Freemium. 12,000 vCPU-minutes are free every month, then $0.001 per vCPU-minute, billed by the millisecond.

## Links

- Website: <https://zipline.fast/>
- Pricing: <https://zipline.fast/pricing>
- Docs: <https://zipline.fast/docs>
