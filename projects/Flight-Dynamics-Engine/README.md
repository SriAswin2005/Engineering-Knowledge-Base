# Flight-Dynamics-Engine

A command-driven aircraft simulator compares Euler and RK4 integration.

**A · Little or no familiarity** · AI involvement confirmed. Exact contribution split unknown.

[Public repository](https://github.com/SriAswin2005/Flight-Dynamics-Engine) · Scientific computing · Implementation present · Static + selected tests · 2026-12-13

[main @ a5e0b299dc](https://github.com/SriAswin2005/Flight-Dynamics-Engine/tree/a5e0b299dc8a8dc4792e2384a42e0c715f95530e) · 2 commits · 2026-08-25 to 2026-11-27

Related records include [Flight-Dynamics](../Flight-Dynamics/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

src/main.cpp loads JSON defaults and assembles an Aircraft from components. FlightSimulation binds the aircraft, parameters, controls and a replaceable integrator. The initial choice is RK4 with a 0.01 s step. The bench command works on a copy to preserve the live state. PerformanceModel and the evolving state answer different questions. A component rating alone cannot predict the integrated trajectory.

## Dynamics

StateVector represents position in north/east/down coordinates, velocity and rates in body coordinates, and Euler orientation. FlightModel::derivative rotates body velocity into inertial coordinates. Translational acceleration includes the rotating-frame correction −ω×v. Rotational acceleration uses diagonal inertia and the gyroscopic term −ω×(Iω). Controls are bounded. Euler coordinates require care near vertical pitch.

Euler samples the derivative once. RK4 samples four slopes with weights 1,2,2,1 divided by six. Both use fixed-size state operations. Global truncation error for smooth trajectories is first and fourth order respectively. Neither method guarantees accuracy at arbitrary time steps.

## Reproduction and verified results

Use CMake 3.20+ and C++17. Run `cmake -S . -B build`, `cmake --build build`, then `ctest --test-dir build --output-on-failure`. The vehicle_simulator target uses configs/default.json.

CMake was unavailable here. Compiled src/*/*.cpp with g++ -O2 -std=c++17 and the include directory, linked each test program separately and copied the default config directory. All three exited zero. The exponential decay test reported error ratios of 16.68 for RK4 and 2.04 for Euler when halving the step from 0.1 to 0.05. AllocationTests counted zero heap allocations inside 100,000 RK4 steps. These tests establish properties of the tested code paths. Physical calibration against flight measurements remains unknown.


## Source guide

- [CMakeLists.txt](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/CMakeLists.txt)
- [README.md](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/README.md)
- [include/aircraft/Aircraft.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/aircraft/Aircraft.hpp)
- [include/aircraft/AircraftConfig.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/aircraft/AircraftConfig.hpp)
- [include/components/Component.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/Component.hpp)
- [include/components/Elevator.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/Elevator.hpp)
- [include/components/Engine.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/Engine.hpp)
- [include/components/LandingGear.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/LandingGear.hpp)
- [include/components/Propeller.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/Propeller.hpp)
- [include/components/Rudder.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/Rudder.hpp)
- [include/components/Wing.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/components/Wing.hpp)
- [include/dynamics/DynamicsModel.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/dynamics/DynamicsModel.hpp)
- [include/dynamics/FlightModel.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/dynamics/FlightModel.hpp)
- [include/dynamics/FlightParameters.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/dynamics/FlightParameters.hpp)
- [include/dynamics/FlightSimulation.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/dynamics/FlightSimulation.hpp)
- [include/dynamics/Integrator.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/dynamics/Integrator.hpp)
- [include/dynamics/StateVector.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/dynamics/StateVector.hpp)
- [include/math/Mat3.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/math/Mat3.hpp)
- [include/math/Vec3.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/math/Vec3.hpp)
- [include/simulation/PerformanceModel.hpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/include/simulation/PerformanceModel.hpp)
- [src/aircraft/Aircraft.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/aircraft/Aircraft.cpp)
- [src/aircraft/AircraftConfig.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/aircraft/AircraftConfig.cpp)
- [src/components/Component.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/Component.cpp)
- [src/components/Elevator.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/Elevator.cpp)
- [src/components/Engine.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/Engine.cpp)
- [src/components/LandingGear.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/LandingGear.cpp)
- [src/components/Propeller.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/Propeller.cpp)
- [src/components/Rudder.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/Rudder.cpp)
- [src/components/Wing.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/components/Wing.cpp)
- [src/dynamics/FlightModel.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/dynamics/FlightModel.cpp)
- [src/dynamics/FlightSimulation.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/dynamics/FlightSimulation.cpp)
- [src/dynamics/Integrator.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/dynamics/Integrator.cpp)
- [src/main.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/main.cpp)
- [src/simulation/PerformanceModel.cpp](https://github.com/SriAswin2005/Flight-Dynamics-Engine/blob/a5e0b299dc8a8dc4792e2384a42e0c715f95530e/src/simulation/PerformanceModel.cpp)

38 of 40 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
