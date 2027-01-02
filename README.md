# Awesome Structural Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source libraries, software and free tools for structural engineering.

This project aims to build an open list of tools and libraries for structural engineering. The goal is to gather the available resources on the topic in one place, making it easier to find tools and to grow the structural engineering ecosystem on GitHub.

Contributions are welcome! Please read the [contribution guidelines](contributing.md) first.

**Legend:** 🐍 Python · 🟣 Julia · 🟦 JavaScript/TypeScript · ⚙️ C, C++ or Fortran · 🌐 Runs in the browser · 🖥️ Desktop application · 📊 Excel/VBA · 🔒 Restricted license (non-commercial or proprietary) · 💤 Not maintained (no updates for 2+ years)

## Contents

- [Section Properties](#section-properties)
- [Concrete Design](#concrete-design)
- [Steel and Thin-Walled Members](#steel-and-thin-walled-members)
- [Beam, Frame and Truss Analysis](#beam-frame-and-truss-analysis)
- [Finite Element Analysis](#finite-element-analysis)
- [Analysis Libraries Comparison](#analysis-libraries-comparison)
- [Bridges](#bridges)
- [Foundations](#foundations)
- [Strut-and-Tie](#strut-and-tie)
- [Reliability](#reliability)
- [Fatigue](#fatigue)
- [Calculation Reports and Units](#calculation-reports-and-units)
- [BIM and Computational Design](#bim-and-computational-design)
- [Spreadsheets](#spreadsheets)
- [Brazilian Standards (ABNT)](#brazilian-standards-abnt)
- [Web Tools](#web-tools)
- [Learning Resources](#learning-resources)
- [Data](#data)

## Section Properties

- [section-properties](https://github.com/robbievanleeuwen/section-properties) - Analysis of arbitrary cross-sections using the finite element method, with geometric, warping and plastic properties and stress plots. 🐍

## Concrete Design

- [concrete-properties](https://github.com/robbievanleeuwen/concrete-properties) - Analysis of reinforced concrete, prestressed and steel-concrete composite sections, with detailed plots of stresses, bending moments and curvatures. 🐍
  - Standards: AS 3600:2018 (Australia), NZS 3101:2006 (New Zealand)
  - [x] Biaxial bending
  - [x] Moment-curvature response
  - [x] Stress analysis
  - [x] .dxf import
  - [ ] Material database
- [structuralcodes](https://github.com/fib-international/structuralcodes) - Library maintained by *fib* (International Federation for Structural Concrete) that implements design code formulas, such as Eurocode 2 and the *fib* Model Code, with section integrators for reinforced concrete sections. 🐍
- [HollowRC](https://github.com/Kleissl/HollowRC) - Design of hollow reinforced concrete sections under combined actions (axial force, biaxial bending, shear and torsion). 🐍
- [interaction-diagram](https://github.com/onurkoc/interaction-diagram) - M-N interaction diagram of rectangular reinforced concrete sections according to SIA 262 and EN 1992-1-1, also available [in the browser](https://interaction-diagram.onurkoc.net). 🐍 🌐

## Steel and Thin-Walled Members

- [MSASect2](https://github.com/zsulsw/MSASect2) - Matrix Structural Analysis Software for Arbitrary Cross-sections, focused on steel sections, with buckling, biaxial bending, section properties and a useful interface. 🖥️ 🔒
  - Although the GitHub repository is licensed under Apache 2.0, the project states that it is intended for academic and educational use and has a separate commercial license.
  - [x] Biaxial bending
  - [x] Stress analysis
  - [x] .dxf import and export
  - [x] Material and section database
- [pyCUFSM](https://github.com/brookshsmith/pyCUFSM) - Port of CUFSM (Constrained and Unconstrained Finite Strip Method) for the buckling analysis of thin-walled members, such as cold-formed steel sections. 🐍
- [steel-weight-calculator](https://github.com/ultratechai/steel-weight-calculator) - Weight and tonnage list for European hot-rolled sections (IPE, HEA, HEB, UPN) and steel plates, with CSV export, also available [in the browser](https://ultratechai.github.io/steel-weight-calculator/). 🟦 🌐

## Beam, Frame and Truss Analysis

- [PyNite](https://github.com/JWock82/Pynite) - One of the most complete libraries for 2D and 3D structural analysis with frame and plate elements, load combinations, P-Δ analysis and 3D visualization of models and results. 🐍
  - [x] 3D structural analysis
  - [x] Plate elements
  - [x] Load combinations
- [anaStruct](https://github.com/anastruct/anaStruct) - 2D analysis of frames and trusses, including non-linear nodes and plots of internal forces and displacements. 🐍
- [Symbeam](https://github.com/amcc1996/symbeam) - Educational library that solves simple and continuous beams symbolically and plots bending moment, shear force and deflection. 🐍
- [PyCBA](https://github.com/ccaprani/pycba) - Continuous beam analysis with a module dedicated to bridges, including critical values and positions and vehicle datasets. 🐍
  - Standards: AS 5100 (Australia)
  - [x] Moving loads
  - [x] Envelopes
  - [x] Influence lines
- [TrussPy](https://github.com/adtzlr/trusspy) - Non-linear (geometric and material) truss solver with path-following methods to trace equilibrium paths. 🐍 💤
- [StructPy](https://github.com/BrianChevalier/StructPy) - Structural analysis library based on the direct stiffness method. 🐍 💤
- [Ftool](https://www.ftool.com.br/) - Free program for 2D frame analysis developed by Tecgraf/PUC-Rio, widely used for teaching in Brazil. 🖥️ 🔒
- [EduBeam](https://github.com/janvorisek/edubeam) - Open-source web app for 2D analysis of beams, frames and trusses, with no installation. Its solver is the TypeScript library [EduBeam FEM](https://github.com/EduBeamApp/fem). 🌐
  - [x] Beams, frames and trusses with hinges and member loads
  - [x] Reactions, normal force, shear force and bending moment diagrams, deflections
  - [x] Share links and project files

## Finite Element Analysis

- [OpenSees](https://github.com/OpenSees/OpenSees) - Open System for Earthquake Engineering Simulation, a framework for non-linear static and dynamic analysis of structural and geotechnical systems, widely used in earthquake engineering research. ⚙️
- [OpenSeesPy](https://github.com/zhuminjie/OpenSeesPy) - Python interpreter of OpenSees. 🐍
- [opsvis](https://github.com/sewkokot/opsvis) - Plotting and post-processing of OpenSeesPy models. 🐍
- [NuSA](https://github.com/JorgeDeLosSantos/nusa) - Simple finite element analysis library with visual outputs and plane elements. Meshes are generated with [Gmsh](https://gmsh.info), which must be installed. 🐍
- [AgentFEM](https://github.com/haoming-luo/agentfem) - Python framework for finite element studies with FEniCSx, including a reproducible Scordelis-Lo shell roof benchmark. 🐍
- [CalculiX](https://github.com/Dhondtguido/CalculiX) - Three-dimensional finite element program for linear and non-linear static, dynamic and thermal analysis, with an input format similar to Abaqus. ⚙️
- [code_aster](https://www.code-aster.org) - General-purpose finite element solver developed by EDF for structural and thermo-mechanical analysis, covering non-linear, dynamic, fatigue and fracture mechanics problems. ⚙️

## Analysis Libraries Comparison

Main capabilities of the open-source analysis tools in this list. Check each project's documentation for details.

| Tool       | Dimension | Elements                                     | Non-linear analysis                     | Dynamic analysis    | License              |
| ---------- | --------- | -------------------------------------------- | --------------------------------------- | ------------------- | -------------------- |
| PyNite     | 3D        | Frames, springs, plates                      | P-Δ, tension/compression-only, pushover | Modal               | MIT                  |
| anaStruct  | 2D        | Frames, trusses, springs                     | Non-linear nodes                        | No                  | LGPL-3.0             |
| TrussPy    | 3D        | Trusses                                      | Geometric and material                  | No                  | GPL-3.0              |
| EduBeam    | 2D        | Beams, frames, trusses                       | No                                      | No                  | GPL-3.0              |
| NuSA       | 2D        | Springs, bars, beams, trusses, plane stress  | No                                      | No                  | MIT                  |
| OpenSees   | 2D/3D     | Frames, trusses, shells, solids, zero-length | Geometric and material                  | Modal, time history | Custom (UC Berkeley) |
| CalculiX   | 3D        | Beams, shells, solids                        | Geometric, material, contact            | Modal, time history | GPL-2.0              |
| code_aster | 3D        | Beams, shells, solids                        | Geometric, material, contact            | Modal, time history | GPL-3.0              |

## Bridges

- [ospgrillage](https://github.com/ssp-research/ospgrillage) - Wrapper around OpenSeesPy dedicated to the modelling and analysis of bridge deck grillage models. 🐍

## Foundations

- [FoundationDesign](https://github.com/kunle009/FoundationDesign) - Modelling, analysis and code-compliant design of foundations according to Eurocode 2 and Eurocode 7. 🐍

## Strut-and-Tie

- [STM](https://gitlab.stud.idi.ntnu.no/martgrah/stm) - Strut-and-tie modelling tool developed as part of a master's thesis. The code behaves well, but the interface is limited, so it works best as an engine for other tools. 🐍

## Reliability

- [Pystra](https://github.com/pystra/pystra) - Structural reliability analysis with FOSM, FORM, SORM and Monte Carlo, easy definition of limit states and extensive documentation and theory. 🐍
  - [x] FORM
  - [x] FOSM
  - [x] SORM
  - [x] Monte Carlo
  - [ ] Plots (reliability tools in MATLAB usually plot FORM and Monte Carlo convergence out of the box)

## Fatigue

- [fatpack](https://github.com/Gunnstein/fatpack) - Fatigue analysis of data series, with rainflow counting, endurance (S-N) curves and damage calculation. 🐍

## Calculation Reports and Units

- [handcalcs](https://github.com/connorferster/handcalcs) - Renders Python calculations as LaTeX, showing the formula, the substituted values and the result, like a hand calculation. Useful for calculation reports in Jupyter. 🐍
- [forallpeople](https://github.com/connorferster/forallpeople) - SI units library with engineering-friendly output that works well together with handcalcs. 🐍
- [CalcBasis](https://github.com/CalcBasis/calcbasis) - Open-source calculation engine and MCP server for structural steel, connections, loads and related mechanical checks, with unit validation, applicability checks and cited standards. 🐍

## BIM and Computational Design

- [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) - Library and geometry engine for reading and writing IFC (BIM) files, with Python bindings and the Bonsai add-on for Blender. ⚙️ 🐍
- [COMPAS](https://github.com/compas-dev/compas) - Framework for research in architecture, engineering and digital fabrication, with geometry and data structures and integrations with Rhino/Grasshopper and Blender. 🐍
- [CivPy](https://github.com/mpewsey/civpy) - Collection of civil engineering tools and algorithms. 🐍 💤

## Spreadsheets

- [xlFrame](https://github.com/LcnGnd/xlFrame) - Excel/VBA modules for 2D frame analysis, a good alternative for those who prefer to work in Excel. 📊 💤

## Brazilian Standards (ABNT)

Tools that implement Brazilian design standards.

- [FConcrete](https://github.com/luisggc/FConcrete) - Design of reinforced concrete beams according to NBR 6118:2014, with [documentation](https://fconcrete.readthedocs.io) and usage examples. 🐍
- [NBR 6118-ts](https://github.com/Brunoengi/NBR6118-ts) - Library that implements NBR 6118:2023 calculations, with models for concrete, reinforcing and prestressing steel and load combinations. No license specified. 🟦 🔒
- [Navier](https://github.com/Anderson3/Navier) - Desktop program for the design of reinforced concrete members (beams, columns and slabs) according to NBR 6118:2014. No license specified. 🐍 🖥️ 🔒 💤
- [NBR6123.jl](https://github.com/tunelipt/NBR6123.jl) - Implementation of wind load calculations according to NBR 6123. 🟣

## Web Tools

Free browser-based tools that are not open-source.

- [BuildRefs Steel Sections](https://buildrefs.com/sections/) - Steel section property tables (AISC and international shapes) with dimensions and design properties, alongside 239+ structural and construction calculators. 🌐 🔒
- [Calculadora Estructuras](https://www.calculadoraestructuras.es/prontuario-perfiles/) - Tables of 600 European steel sections (IPE, HEA, HEB, UPN, angles and tubes per EN 10365 / EN 10210-2), with a composite-section calculator. Spanish UI, CTE and Eurocode 3. 🌐 🔒
- [Caltuto](https://caltuto.com/en/beam-calculator) - Reactions, shear and moment diagrams for beams, frames and trusses with a full step-by-step solution, plus deflections, section properties and Mohr's circle, in 16 languages. Model and reactions are free, the full steps are paid. 🌐 🔒
- [Concrete Calculator Hub](https://concreteestimatorhub.com/) - Concrete quantity estimates for slabs, footings, post holes and ready-mix orders. 🌐 🔒
- [Concrete Quantity](https://concretequantity.com) - 77 free concrete calculators for quantity and materials estimation for slabs, footings, walls, columns and stairs, with formulas, worked examples and imperial and metric units; no signup. 🌐 🔒
- [FramingBlueprint](https://framingblueprint.com/) - Free browser-local North American carpentry and deck framing calculators for stair stringers, roof rafters, deck joists, deck beams, and board feet, with 1/16-inch SVG blueprints and IRC R311.7 and AWC DCA-6 presets. 🌐 🔒
- [Cvil Eurocode Calculators](https://cvil.nl/calculators/) - Wind loads, load combinations, steel, timber and concrete beams, and concrete sections to the Eurocodes with the Dutch National Annexes, showing the clause, formula and substituted values for each step. 🌐 🔒
- [PolyCalc Beam Calculator](https://www.polycalc.online/beam-calculator) - Shear, moment and deflection diagrams for simple, cantilever and continuous beams, alongside truss, Mohr's circle and section property tools. 🌐 🔒
- [Steel Weight Calculator](https://steelweight-calculator.com/) - Theoretical mass calculator and printable section charts for plates, bars, pipes, HSS tubing, rebar, and rolled beams (AISC, EN 10365, BS 4, IS 808) in imperial and metric units. 🌐 🔒
- [SteelBOMCalc](https://steelbomcalc.com/) - Multi-line steel and metal Bill of Materials (BOM) weight calculator for mixed alloys and shapes (plates, 14 US sheet gauges 7–30 GA, bars, pipes, HSS tubing, angles, channels, I-beams, and #3–#11 rebar) with 45,000 lb flatbed truckload utilization and CSV takeoff export; browser-local, no signup. 🌐 🔒

## Learning Resources

- [Bridge Stress Test](https://antgames.ai/play/bridge-stress-test/) - Interactive physics bridge-building simulation with timber, rope, iron and steel, live stress colours, slow-motion break replay, 60 railway levels, a sandbox and a level editor. 🌐 🔒
- [Matrix Structural Analysis, 2nd Edition](https://digitalcommons.bucknell.edu/books/7/) - Textbook by McGuire, Gallagher and Ziemian, made freely available by the authors, that uses the [MASTAN2](https://www.mastan2.com) software for examples.
- [MIT 1.571 Structural Analysis and Control](https://ocw.mit.edu/courses/1-571-structural-analysis-and-control-spring-2004/) - Course notes on structural analysis and structural motion control.
- [MIT 2.092 Finite Element Analysis of Solids and Fluids I](https://ocw.mit.edu/courses/2-092-finite-element-analysis-of-solids-and-fluids-i-fall-2009/) - Video lectures by Prof. K. J. Bathe on the finite element method.
- [MIT 4.440 Basic Structural Design](https://ocw.mit.edu/courses/4-440-basic-structural-design-spring-2009/) - Introductory course on structural design for architects and engineers.
- [Portwood Digital](https://portwooddigital.com/) - Blog with tips and background on OpenSees by one of its core developers.
- [Structural Model Checks](https://github.com/sharifpr-ir/structural-model-checks) - Twelve benchmark structures with exact answers to rebuild in any analysis software, including settlement, temperature, buckling and vibration cases, with a guide to common causes of a mismatch. 🐍

## Data

- [PEER Ground Motion Database](https://ngawest2.berkeley.edu/) - Recorded earthquake ground motions for time history analysis, with search and scaling to a target spectrum.
- [Center for Engineering Strong Motion Data](https://strongmotioncenter.org/) - Strong motion records from earthquakes and instrumented structures.

## Related Lists

- [Awesome Civil Engineering](https://github.com/QuantumNovice/awesome-civil-engineering) - Software and resources for all civil engineering disciplines.
- [Awesome FEM4CFD](https://github.com/chennachaos/awesome-FEM4CFD) - Finite element resources for computational fluid dynamics and heat transfer.
