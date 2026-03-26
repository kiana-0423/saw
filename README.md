# Saw

- An agent for Chemical simulations

``` text
saw/
├─ README.md
├─ pyproject.toml
├─ .env.example
├─ configs/
│  ├─ app.yaml
│  ├─ llm.yaml
│  ├─ scheduler.yaml
│  ├─ codes/
│  │  ├─ cp2k.yaml
│  │  ├─ gaussian.yaml
│  │  ├─ orca.yaml
│  │  ├─ lammps.yaml
│  │  └─ vasp.yaml
│  └─ workflows/
│     ├─ geom_opt.yaml
│     ├─ single_point.yaml
│     ├─ freq.yaml
│     ├─ aimd.yaml
│     ├─ scan.yaml
│     └─ mlip_active_learning.yaml
│
├─ src/
│  └─ molagent/
│     ├─ app/
│     │  ├─ main.py
│     │  ├─ cli.py
│     │  ├─ api.py
│     │  └─ dependencies.py
│     │
│     ├─ agent/
│     │  ├─ state.py
│     │  ├─ graph.py
│     │  ├─ planner.py
│     │  ├─ router.py
│     │  ├─ memory.py
│     │  ├─ prompts/
│     │  │  ├─ planner.md
│     │  │  ├─ error_handler.md
│     │  │  ├─ analyst.md
│     │  │  └─ reporter.md
│     │  └─ policies/
│     │     ├─ allowed_tools.py
│     │     ├─ retry_rules.py
│     │     └─ safety_rules.py
│     │
│     ├─ domain/
│     │  ├─ models/
│     │  │  ├─ task.py
│     │  │  ├─ structure.py
│     │  │  ├─ calculation.py
│     │  │  ├─ result.py
│     │  │  ├─ workflow.py
│     │  │  └─ enums.py
│     │  ├─ schemas/
│     │  │  ├─ input_schema.py
│     │  │  ├─ output_schema.py
│     │  │  └─ report_schema.py
│     │  └─ rules/
│     │     ├─ chemistry_checks.py
│     │     ├─ convergence_rules.py
│     │     ├─ physical_sanity.py
│     │     └─ method_selection.py
│     │
│     ├─ tools/
│     │  ├─ structure_tools/
│     │  │  ├─ io.py
│     │  │  ├─ build.py
│     │  │  ├─ modify.py
│     │  │  ├─ constraints.py
│     │  │  ├─ surface.py
│     │  │  ├─ supercell.py
│     │  │  └─ scan_path.py
│     │  ├─ input_generators/
│     │  │  ├─ cp2k.py
│     │  │  ├─ gaussian.py
│     │  │  ├─ orca.py
│     │  │  ├─ lammps.py
│     │  │  └─ common.py
│     │  ├─ execution/
│     │  │  ├─ runner_local.py
│     │  │  ├─ runner_slurm.py
│     │  │  ├─ runner_pbs.py
│     │  │  ├─ runner_fireworks.py
│     │  │  ├─ monitor.py
│     │  │  └─ artifact_sync.py
│     │  ├─ parsers/
│     │  │  ├─ cp2k_parser.py
│     │  │  ├─ gaussian_parser.py
│     │  │  ├─ orca_parser.py
│     │  │  ├─ lammps_parser.py
│     │  │  └─ generic_status.py
│     │  ├─ analysis/
│     │  │  ├─ energy.py
│     │  │  ├─ geometry.py
│     │  │  ├─ spectra.py
│     │  │  ├─ diffusion.py
│     │  │  ├─ reaction_profile.py
│     │  │  └─ eis_or_fitting.py
│     │  └─ reporting/
│     │     ├─ summary.py
│     │     ├─ markdown_report.py
│     │     ├─ plotters.py
│     │     └─ export_json.py
│     │
│     ├─ workflows/
│     │  ├─ base.py
│     │  ├─ geom_opt_flow.py
│     │  ├─ single_point_flow.py
│     │  ├─ freq_flow.py
│     │  ├─ aimd_flow.py
│     │  ├─ scan_flow.py
│     │  ├─ ts_search_flow.py
│     │  └─ active_learning_flow.py
│     │
│     ├─ services/
│     │  ├─ task_service.py
│     │  ├─ structure_service.py
│     │  ├─ calculation_service.py
│     │  ├─ workflow_service.py
│     │  ├─ provenance_service.py
│     │  └─ report_service.py
│     │
│     ├─ storage/
│     │  ├─ db/
│     │  │  ├─ models.py
│     │  │  ├─ repositories.py
│     │  │  └─ session.py
│     │  ├─ object_store/
│     │  │  ├─ local_fs.py
│     │  │  └─ s3_fs.py
│     │  ├─ checkpoints/
│     │  │  └─ langgraph_store.py
│     │  └─ provenance/
│     │     ├─ aiida_adapter.py
│     │     └─ lineage_store.py
│     │
│     ├─ integrations/
│     │  ├─ ase_adapter.py
│     │  ├─ pymatgen_adapter.py
│     │  ├─ jobflow_adapter.py
│     │  ├─ fireworks_adapter.py
│     │  ├─ aiida_adapter.py
│     │  ├─ slurm_adapter.py
│     │  └─ llm_adapter.py
│     │
│     ├─ observability/
│     │  ├─ logging.py
│     │  ├─ tracing.py
│     │  ├─ metrics.py
│     │  └─ events.py
│     │
│     └─ tests/
│        ├─ test_structure_tools.py
│        ├─ test_input_generators.py
│        ├─ test_parsers.py
│        ├─ test_workflows.py
│        └─ test_agent_routing.py
│
├─ scripts/
│  ├─ run_local.py
│  ├─ submit_slurm.py
│  ├─ reparse_outputs.py
│  └─ bootstrap_db.py
│
├─ workspace/
│  ├─ tasks/
│  ├─ runs/
│  ├─ cache/
│  ├─ reports/
│  └─ failed/
│
└─ docs/
   ├─ architecture.md
   ├─ tool_contracts.md
   ├─ workflow_specs.md
   └─ deployment.md
```
