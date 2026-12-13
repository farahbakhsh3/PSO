# Particle Swarm Optimization (C#)

A Windows Forms application demonstrating Particle Swarm Optimization (PSO) for numerical optimization. Users can configure the swarm, choose minimization or maximization, run the optimizer, inspect particle/global-best results, and plot positions for two-dimensional problems.

## Features

- Select minimization or maximization.
- Configure swarm size, iteration count, search bounds, velocity bounds, inertia weight, acceleration coefficients, inertia damping, and decimal precision.
- Select a fitness function through the application's fitness-function selector.
- Display global-best and per-particle results in a tree view.
- Display global-best fitness history.
- Plot particle and global-best positions when the problem dimension is two.
- Display elapsed execution time.

This repository contains a desktop demonstration; it does not expose a separate CLI or reusable library API.

## Requirements

- Windows
- Visual Studio or compatible MSBuild tooling
- .NET Framework 4.6 developer/targeting pack

The target framework is declared in `PSO/PSO.csproj`. The project uses Windows Forms and the framework's charting component.

## Build and run

1. Open `PSO.sln` in Visual Studio.
2. Load the `PSO` project.
3. Select Debug or Release.
4. Build the solution.
5. Start the application from Visual Studio.

## Using the application

1. Select Minimization or Maximization.
2. Choose a fitness function.
3. Set the problem dimension, position bounds, velocity bounds, swarm size, and iteration count.
4. Set inertia (`W`), acceleration coefficients (`C1`, `C2`), inertia multiplier (`wMira`), and decimal precision.
5. Run the optimizer and inspect the global-best and particle output.
6. For a two-dimensional problem, open the plot view.

The implementation clamps updated positions and velocities to their configured bounds. Fitness comparison follows the selected optimization mode.

## Repository layout

- `PSO.sln` — Visual Studio solution.
- `PSO/PSO.csproj` — Windows Forms project targeting .NET Framework 4.6.
- `PSO/Program.cs` — application entry point.
- `PSO/frmMainPSO.cs` and designer/resource files — main interface and optimization logic.
- `PSO/frmPlotPSO.cs` and designer/resource files — plotting interface.
- `PSO/clsFitness.cs` — fitness-function implementation.
- `LICENSE` — license terms.

## Validation

No automated test project or test command is present. Build with Visual Studio/MSBuild to validate compilation. Manually exercise both optimization modes and the two-dimensional plotting path.

## Limitations

- The application targets legacy .NET Framework 4.6 and Windows Forms.
- Plot data is populated only for two-dimensional positions.
- UI values are parsed directly; invalid or inconsistent parameter combinations can cause runtime errors or poor optimization results.
- Automated regression tests are not included.

## License

See [LICENSE](LICENSE).
