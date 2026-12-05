# Numerical Simulation of an Axial-Flow Pump Using ANSYS CFX

> Academic CFD portfolio project focused on an axial-flow pump and a reproducible simulation workflow.

## Project Overview

This project presents a computational fluid dynamics workflow for an axial-flow pump with three blade rows: the Inlet Guide Vane (IGV), Impeller (IMP), and Diffuser Vane (DV). The workflow connects blade-row geometry, passage meshing, numerical simulation, and post-processing using ANSYS tools and Python-based analysis.

This public overview describes the engineering approach without including unpublished operating conditions, native model files, raw field data, or internal parameter tables. It includes only the explicitly approved geometry, mesh, and sanitized preliminary solver figures.

## Research Objectives

- Establish a traceable workflow from blade-row geometry through CFD post-processing.
- Examine how the IGV, impeller, and diffuser contribute to the pump flow field.
- Organize simulation inputs and derived analyses so that each reported quantity can be tied to its source and definition.
- Prepare a foundation for future mesh-sensitivity, validation, and operating-range studies.

## CFD Workflow

```mermaid
flowchart LR
    A[BladeGen] --> B[TurboGrid]
    B --> C[CFX-Pre]
    C --> D[CFX-Solver]
    D --> E[CFD-Post]
    E --> F[Python analysis]
```

- **BladeGen:** develop the blade-row geometry and meridional flow path.
- **TurboGrid:** prepare passage meshes for the rotating and stationary blade rows.
- **CFX-Pre:** define the computational domains, interfaces, physical models, boundary conditions, and solver controls.
- **CFX-Solver:** compute the flow field for the selected operating case.
- **CFD-Post:** inspect field variables and evaluate performance quantities using documented locators and reference frames.
- **Python:** parse exported monitor and field data and create repeatable diagnostic summaries and plots.

## Geometry Modeling Methodology

The pump is represented as a sequence of IGV, impeller, and diffuser blade rows. BladeGen is used to develop the component geometry and meridional flow path. Geometry review considers both component-level shape and the assembly flow path, while preserving the association between each component and its source definition.

The public project description contains no blade coordinates, dimensions, or native geometry files. Geometry figures are included only after design-release review.

![Axial-flow pump assembly](geometry/figures/pump_assembly_3d_view.png)

*Figure 1. Three-row pump assembly showing the IGV, impeller, and diffuser arrangement.*

## Meshing Methodology

TurboGrid is used to prepare passage meshes for the blade rows. Mesh preparation is treated as a documented stage: topology and sizing choices are recorded, quality evidence is checked against its source, and each mesh revision is linked to the corresponding geometry and simulation case before quantitative comparisons are made.

No mesh counts, quality values, or independence claim are included in this public overview. Mesh-independence conclusions require a documented refinement study and corresponding solver results.

![Impeller midspan mesh](mesh/figures/imp_mesh_midspan.png)

*Figure 2. Impeller blade-to-blade midspan mesh view. The image illustrates local topology and does not establish mesh quality or mesh independence.*

## Numerical Simulation Methodology

ANSYS CFX is used to represent the coupled flow through the stationary and rotating blade rows. The setup workflow defines the domains, rotating reference frames, row interfaces, material models, boundary conditions, turbulence treatment, and solver controls. Solver monitoring is reviewed together with mass balance and engineering quantities rather than relying on residuals alone.

Detailed setup values, native solver files, and raw solver output remain excluded. The approved monitor figure is presented separately as a preliminary result.

## Cavitation Analysis Methodology

The study includes multiphase cavitation analysis. Post-processing examines pressure fields and vapour-volume-fraction indicators alongside the overall flow solution. Interpretation requires consistent pressure references, clearly identified velocity frames, and a documented relationship between each plotted field and its extraction location.

Model selection and parameter values are not disclosed in this public overview.

## Post-processing and Data Analysis

CFD-Post is used to inspect pressure and velocity fields, wall quantities, and pump-performance expressions. Exported data are separated into raw source files and processed tables. Python scripts support repeatable parsing, monitor summaries, and diagnostic plots from approved inputs.

Plots are limited to the available data and documented extraction locations. A pump characteristic is not inferred from a single operating condition, and field contours are not reconstructed from sparse samples without a supported method.

## Preliminary Results

The available solver histories are preliminary diagnostics. The run was stopped manually, and the plotted histories do not establish solver convergence. No mesh-independence or experimental-validation claim is made.

![Preliminary solver diagnostics](results/figures/solver_diagnostics.png)

*Figure 3. Preliminary residual, mass-imbalance, Head, and Efficiency monitor histories. The run stopped manually; the plot is not evidence of convergence.*

## Skills and Tools

- **ANSYS:** BladeGen, TurboGrid, CFX-Pre, CFX-Solver, and CFD-Post.
- **CFD methods:** turbomachinery domains, rotating reference frames, blade-row interfaces, multiphase-flow analysis, solver monitoring, and post-processing.
- **Data practice:** source tracking, unit and reference-frame checks, Python automation, NumPy, Matplotlib, and reproducible diagnostic plotting.

## Limitations and Future Work

The work is presented as preliminary simulation research. This overview makes no claim of solver convergence, mesh independence, or experimental validation. Broader conclusions require documented convergence evidence, a mesh-refinement study, suitable validation data, and additional operating conditions.

Future work will strengthen geometry-to-mesh-to-case traceability, complete the required numerical verification studies, and publish only data and figures that have been reviewed for release.
