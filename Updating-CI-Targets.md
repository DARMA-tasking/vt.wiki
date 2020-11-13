## Github workflows (many have been migrated to Azure)

CI primarily takes place using GitHub actions/workflows. The various CI workflows can be found in: [`vt/.github/workflows/*.yml`](https://github.com/DARMA-tasking/vt/tree/develop/.github/workflows).

Most of the workflows follow a [template](https://github.com/DARMA-tasking/vt/blob/develop/scripts/workflow-template.yml) and are configured via a [workflows.ini](https://github.com/DARMA-tasking/vt/blob/develop/scripts/workflows.ini).

If one wants to add a workflow or edit a workflow, the `workflows.ini` file should be modified. **Do not directly edit the workflow file if it has the generated header.**

To regenerate the workflows run the following command from the `vt` directory.

```bash
./scripts/generate-workflow.pl ./scripts/workflow-template.yml ./scripts/workflows.ini
```

This will update all the workflows that are targeted in the `vt/scripts/workflows.ini` file.

## Azure Pipelines

We have migrated the main builds to use Azure pipelines due to reliability/provisioning issues with Github. Most of the workflows follow a [Azure template](https://github.com/DARMA-tasking/vt/blob/develop/scripts/azure-workflow-template.yml) and are configured via a [workflows-azure.ini](https://github.com/DARMA-tasking/vt/blob/develop/scripts/workflows-azure.ini).

To regenerate the pipelines run the following command from the `vt` directory.

```bash
./scripts/generate-workflow.pl ./scripts/azure-workflow-template.yml ./scripts/workflows-azure.ini
```

This will update all the workflows that are targeted in the `vt/scripts/workflows-azure.ini` file.