# StructuralEngineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
This project aim to build an open list of tools, libraries on Structural Engineering: the objective of this project is to organize all available resources on the topic in one environment, making it easier to search for tools and even expand the structural engineering environment at github.

## Section Properties

[Section Properties](https://github.com/robbievanleeuwen/section-properties) is a rich library written in Python for material mechanics. It implements analysis of any section using the finite element method
[BuildRefs Steel Sections](https://buildrefs.com/sections/) is a free browser-based reference of steel section-property tables (AISC and international shapes) with dimensions and design properties, alongside 239+ structural and construction calculators.
[Calculadora Estructuras – steel section tables](https://www.calculadoraestructuras.es/prontuario-perfiles/) is a free browser-based table of 600 European steel sections (IPE, HEA, HEB, UPN, angles and tubes per EN 10365 / EN 10210-2), with a companion composite-section calculator for moment of inertia, centroid and principal axes. Spanish UI, CTE and Eurocode 3.

## Concrete Properties

[Concrete Properties](https://github.com/robbievanleeuwen/concrete-properties) is a rich library written in Python with a focus on reinforced concrete, Prestressed Sections, steel concrete composite sections. This library models sections with their geometric and physical properties, implementing detailed graphical views of stresses, bending moments, deformations, etc.
[Concrete Calculator Hub](https://concreteestimatorhub.com/) is a free browser-based concrete planning resource for concrete volume, bag counts, slabs, footings, post holes, shed bases, and ready-mix quantity estimates.

### Supports standards
- Australian standard AS 3600:2018
- New Zealand concrete design standard NZS3101:2006

### Features
- [x] Biaxial Bending Moment
- [x] Moment Curvature Response
- [x] Stress Analysis
- [x] Support .dxf
- [ ] Material Database

## Symbeam

[Symbeam](https://github.com/amcc1996/symbeam) is a library wrote in Python for educational purposes. The library models simple or continuous beams with different loading situations. The module has a plot of the bending moment, shear force and displacement of the element.
[PolyCalc Beam Calculator](https://www.polycalc.online/beam-calculator) is a free browser-based beam calculator that draws shear, moment and deflection diagrams for simple, cantilever and continuous beams, alongside free truss, Mohr's circle and section property tools. No signup.

## Pystra

[Pystra](https://github.com/pystra/pystra?tab=readme-ov-file) is a library wrote in Python focused on structural reliability. The library has the most used methods for determining the design point, such as FOSM, FORM, Monte Carlo and SORM. Provide easy implementation of limit states and analyses, in addition to rich documentation and theory

### Features
- [x] FORM
- [x] FOSM
- [x] SORM
- [x] Monte Carlo
- [ ] Plot

The only disadvantage of the lib is the lack of native plots. Libs wrote in mathlab focuses on reliability have natively plots of the number of iterations in FORM and Monte Carlo, in addition to other graphs

## PyNite

[PyNite](https://github.com/JWock82/PyNite?tab=readme-ov-file) is one of the most complete libraries written in Python for structure analysis. The module features analyzes in the 2d and 3d plane of linear, planar elements. Also provide load combinations, stability analysis and visualization of results and models (supports 3D)

### Features
- [x] 3D structure analysis
- [x] Plane analysis
- [x] Load combinations

## Pycba

[Pycba](https://github.com/ccaprani/pycba?tab=readme-ov-file) is a library focused on continuous beam analysis. The lib has a module dedicated to bridge analysis, including analysis of Critical Values and Positions, vehicle dataset, etc.

### Supports standards
- Australian standard AS 5100

### Features
- [x] Moving Load
- [x] Envelopes
- [x] Influence Lines

## MSASect2 

[MSASect2](https://github.com/zsulsw/MSASect2) pretend to be a open source software for structural analysis focus on steel sections. Even though they claim to be a open source and the license on github be apache 2.0, there are a explicit commercial license for MSASect2. Regarding the features, the project focuses on steel sections, with buckling, biaxial-bending moment and proprieties are the main characteristics of MSASect2. All this, summed with a useful interface, makes MSASect2 an extraordinary open-source software.

### Features
- [x] Biaxial Bending Moment
- [x] Stress Analysis
- [x] Support and export .dxf
- [x] Material and section Database

### STM
[STM](https://gitlab.stud.idi.ntnu.no/martgrah/stm) is a project wrote on Python and focus on Trust and Tie modeling. Originally, the STM was devolpe as part of a master program and the objective of STM is aligne with academic purpose. The code behaviors seem to be satisfactory however the program'sinterface is poor and counterintuitive. Overall, the code is a great opportunity as engine for other codes. 

## pyCUFSM

[pyCUFSM](https://github.com/ClearCalcs/pyCUFSM?tab=readme-ov-file)

## FoundationDesign

[FoundationDesign](https://github.com/kunle009/FoundationDesign)

## Ospgrillage 

[Ospgrillage](https://monashsmartstructures.github.io/ospgrillage/index.html)

## Nusa

[Nusa](https://github.com/JorgeDeLosSantos/nusa) is a lib for MFE analysis write on Python. The lib use the GSHM as a engine to build the elements due to it need the GSHM installed to work that can be a restriction for use.

### Features
- [x] Visual Outputs
- [x] Simplicty
- [x] Slabs

## Trusspy

[Trusspy](https://github.com/adtzlr/trusspy)

## HollowRC

[HollowRC](https://github.com/Kleissl/HollowRC)

## Interaction-Diagram

[Interaction](https://github.com/onurkoc/interaction-diagram)

## Civpy

[Civpy](https://civpy.readthedocs.io/en/latest/)

## anaStruct

[anaStrcut](https://github.com/ritchie46/anaStruct)


## xlFrame

[xlFrame](https://github.com/LcnGnd/xlFrame) is a group of mod for structural analysis for Excel powered by VBA. It is a good alternative for who wanna use excel to MFE 2D.

## Fatpack

[Fatpack](https://github.com/Gunnstein/fatpack)

## StructPy

[StructPy](https://github.com/BrianChevalier/StructPy?tab=readme-ov-file)

## EduBeam

[EduBeam](https://github.com/janvorisek/edubeam) is a free, open-source web app for 2D structural analysis of beams, frames and trusses, running in the browser with no installation. Its solver is the TypeScript library [EduBeam FEM](https://github.com/EduBeamApp/fem).

### Features
- [x] Beams, frames and trusses with hinges and member loads
- [x] Reactions, normal force, shear force and bending moment diagrams, deflections
- [x] Share links and project files
