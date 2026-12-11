# FireSat CesiumJS Application - by Matthew Smith

## 1. Project Summary

The FireSAT Computer-Aided Space Mission Analysis Application was developed to demonstrate how satellite-based technology and geospatial visualization can support wildfire monitoring and Earth observation missions. Satellite missions involve complex relationships between orbital mechanics, spacecraft positioning, sensor coverage, and ground-based targets. Understanding these relationships can be challenging without an interactive visualization environment. This project addresses that challenge by creating a 3D space mission analysis application using CesiumJS, allowing users to visualize a simulated FireSAT-1 satellite orbiting Earth while monitoring a designated wildfire target in the Sierra Nevada Foothills of California. The application integrates orbital calculations, satellite positioning, sensor field-of-view analysis, target visibility detection, and ground station visualization into a single interactive environment. By combining these capabilities, FireSAT provides an accessible way to explore fundamental space mission concepts, understand satellite-to-ground observation geometry, and demonstrate how satellite systems could contribute to wildfire monitoring and environmental awareness.


## 2. Project Narrative
### Overview

FireSAT is an interactive 3D satellite mission simulation developed using CesiumJS and JavaScript. The application represents a conceptual Earth-observation mission in which a simulated satellite, FireSAT, travels along a predefined orbital trajectory while monitoring a designated wildfire location.

The application uses a 3D representation of Earth to display the satellite, orbital trajectory, wildfire target, observation sensor, sensor footprint, and ground station. Users can interact with the environment through a mission control interface that provides information about the satellite's orbital parameters and geospatial observation status.

The simulation also incorporates Cesium's terrain and 3D building capabilities to provide a more realistic representation of Earth's surface.

### Project Goal

The primary goal of the project is to develop an accessible computer-aided space mission analysis environment that demonstrates the relationship between satellite orbital motion and Earth-based observation targets.

Specific objectives include:

* Simulate a satellite orbit at an adjustable altitude of approximately 300–1,000 km.
* Calculate orbital radius and orbital period using fundamental orbital mechanics equations.
* Visualize the satellite's orbital trajectory around Earth.
* Simulate a wildfire observation target in California.
* Calculate satellite-to-target distance and observation elevation angle.
* Determine whether the wildfire target is within the satellite sensor's observation range.
* Display a dynamic sensor footprint and observation connection.
* Visualize a ground station near Sacramento, California.
* Provide interactive camera controls and mission monitoring features.

This application aims to make fundamental space mission analysis concepts easier to understand through real-time visualization and user interaction.

### Development

The application was developed using HTML, CSS, JavaScript, and CesiumJS.

CesiumJS provides the underlying 3D globe visualization and geospatial environment, while JavaScript handles the orbital calculations, satellite movement, observation geometry, and interactive mission controls.

The development process involved several major components which include:
* 3D Earth environment
* Satellite Orbit Simulation
* Wildfire Observation and Sensor Analysis 
* Ground Station integration
* Mission Control Interface

### Results 

The completed application successfully demonstrates a conceptual satellite observation mission within a 3D Earth environment. FireSAT follows a simulated orbital trajectory, while the wildfire target and ground station remain geographically positioned on Earth's surface. The application dynamically calculates the satellite's distance from the wildfire target and its observation elevation angle. When the target falls within the simulated sensor's visibility conditions, the interface displays TARGET DETECTED and updates the mission status to Observation Active. The application also provides interactive camera navigation, adjustable orbital parameters, optional 3D buildings, and a mission event log. These capabilities demonstrate how orbital mechanics, geospatial analysis, and interactive 3D visualization can be combined to support the conceptual analysis of an Earth-observation mission.

### Next Steps

There are a couple of improvments that could be made to this FireSAT application including:
* Multiple targets - add additional wildfire locations/targets for the satellite to observe and log
* Better Orbit Propogation - Improved orbit propogation models that include more perturbations for improved accuracy as oppose to using thr basic circular orbit calculation
* Enhanced Mission Control Interface - Have the interface include more information regarding the orbit and mission performance indicators
* Ground Station Calculations - include visibility calculations regarding if the satellite is able to communicate with the gorund station 


## 3. Architecture
### Overview
FireSAT uses a client-side architecture built around CesiumJS. HTML provides the application structure, CSS controls the interface layout and appearance, and JavaScript handles the simulation logic and user interactions. CesiumJS provides the 3D visualization environment, entity management, terrain rendering, and simulation clock.

The application is organized into the following functional components:

* Visualization Layer: Renders Earth, terrain, satellite models, wildfire markers, ground station models, orbital trajectories, and sensor visualization.
* Orbital Mechanics Layer: Calculates orbital radius, orbital period, satellite position, and orbital trajectory.
* Geospatial Analysis Layer: Calculates satellite-to-target distance, elevation angle, and sensor observation conditions.
* Mission Control Layer: Updates mission status, sensor status, and mission event logs.
* User Interface Layer: Provides interactive navigation, altitude adjustment, sensor activation, and 3D environment controls.

### Flowchart of Architecture

flowchart TD

    A[FireSAT Web Application]

    A --> B[HTML and CSS Interface]
    A --> C[JavaScript Simulation Engine]
    A --> D[CesiumJS Visualization]

    B --> E[Mission Control Panel]
    B --> F[Satellite Parameters]

    C --> G[Orbital Mechanics]
    C --> H[Satellite Position]
    C --> I[Geospatial Analysis]
    C --> J[Mission Status and Event Log]

    G --> H
    H --> I

    I --> K[Wildfire Detection]
    I --> L[Sensor Footprint]
    I --> M[Observation Line]

    D --> N[3D Earth and Terrain]
    D --> O[Satellite and Ground Station]
    D --> P[Orbital Trajectory]
    D --> Q[3D Buildings]

    F --> G
    E --> J

### Technical Components

| Component | Technology | Function |
|---|---|---|
| Application structure | HTML5 | Defines interface and simulation elements |
| Styling | CSS3 | Controls panel layout and visual presentation |
| Simulation logic | JavaScript | Handles calculations and interaction |
| 3D visualization | CesiumJS | Renders Earth and mission objects |
| Terrain | Cesium World Terrain | Provides global terrain visualization |
| Building visualization | Cesium OSM Buildings | Provides optional 3D buildings |
| Orbital calculations | JavaScript mathematics | Calculates orbital radius and period |
| Time simulation | Cesium Clock | Controls accelerated satellite movement |
| Mission objects | Cesium Entities | Represents satellite, wildfire, station, and sensor |

### Orbital Mechanics

The orbital model uses the simplified circular-orbit equation:

T = 2π√(r^3/μ)

The orbital radius is calculated as:

r = R_e + h

Where:
R_e is Earth's equatorial radius.
h is satellite altitude.
μ is Earth's gravitational parameter.
The satellite position is calculated using its orbital phase and predefined orbital inclination.

The simulation uses Cesium's JulianDate and Clock functionality to calculate elapsed simulation time and update the satellite's position.

### Geospatial Analysis

The geospatial analysis component evaluates the geometric relationship between FireSAT-1 and the wildfire target.

The application performs the following calculations:

* Retrieves the satellite's current simulated position.
* Calculates the Cartesian displacement between the satellite and wildfire.
* Calculates the satellite-to-target distance.
* Determines the local vertical direction at the wildfire location.
* Calculates the target elevation angle.
* Calculates the off-nadir observation angle.
* Evaluates sensor activation and visibility conditions.

The detection logic is based on three conditions:

* The sensor must be enabled.
* The wildfire target must be above the local horizon.
* The off-nadir angle must be within the sensor's 30-degree half-angle.

When all conditions are satisfied, the application identifies the target as detected.

### Main Applications

The JavaScript code is organized around several primary functions and Cesium objects.

| Function or Object | Responsibility |
|---|---|
| `loadBuildings()` | Loads Cesium OSM Buildings into the 3D environment |
| `getOrbitPositionFromPhase()` | Calculates satellite position along the predefined orbital trajectory |
| `getSatellitePosition()` | Determines satellite position based on simulation time |
| `updateOrbitTrajectory()` | Generates and updates orbital trajectory points |
| `calculateObservation()` | Calculates satellite-to-wildfire observation geometry and detection conditions |
| `addMissionEvent()` | Adds timestamped entries to the mission event log |
| `viewer.clock.onTick` | Updates mission status, sensor detection, distance, and elevation angle |
| `altitudeSlider.addEventListener()` | Allows users to modify satellite altitude and recalculate orbital parameters |
| `sensor-toggle.addEventListener()` | Enables or disables satellite sensor monitoring |
| `buildings-toggle.addEventListener()` | Controls the visibility of 3D buildings |
| `camera-satellite` | Tracks the FireSAT-1 satellite |
| `camera-wildfire` | Navigates the camera to the simulated wildfire target |
| `camera-station` | Navigates the camera to the ground station |
| `camera-overview` | Provides an overview of the wildfire region |
| `camera-reset` | Resets the camera to the initial mission overview |
| `CallbackProperty` | Dynamically updates satellite position, observation geometry, sensor footprint, and visualization properties |
| `VelocityOrientationProperty` | Aligns the satellite model with its calculated velocity direction |
| `viewer.entities.add()` | Adds satellite, wildfire, ground station, sensor, and visualization objects |
| `viewer.camera.flyTo()` | Animates camera movement to selected geographic locations |
| `viewer.flyTo()` | Flies the camera to a selected Cesium entity |

### User Interface and Mission Controls

The FireSAT application includes an interactive mission control interface that allows users to monitor satellite operations, modify orbital parameters, and navigate the 3D environment. The interface is divided into two primary panels: the Mission Control Panel and the Satellite Parameters Panel.

#### A. Mission Control Panel

The Mission Control Panel provides real-time mission information and interactive controls.

| Control | Function |
|---|---|
| Mission Status | Displays the current mission state, including Monitoring and Observation Active |
| Sensor Status | Displays whether the wildfire target has been detected or is outside the observation conditions |
| Target Distance | Displays the calculated distance between FireSAT-1 and the wildfire target |
| Elevation Angle | Displays the calculated observation elevation angle in degrees |
| Satellite Button | Tracks the FireSAT-1 satellite using the Cesium camera |
| Wildfire Button | Navigates the camera to the simulated wildfire target |
| Station Button | Navigates the camera to the ground station near Sacramento, California |
| Overview Button | Provides a regional overview of the wildfire target |
| Reset Camera Button | Returns the camera to the initial mission overview |
| 3D Buildings Toggle | Enables or disables the Cesium OSM Buildings visualization |
| Sensor Monitoring Toggle | Enables or disables the simulated satellite observation sensor |
| Mission Event Log | Records timestamped mission events, including wildfire detection and sensor monitoring changes |

#### B. Satellite Parameters Panel

The Satellite Parameters Panel allows users to modify the satellite's orbital altitude and observe the resulting changes in orbital calculations.

| Parameter | Function |
|---|---|
| Orbit Altitude | Allows users to enter a satellite altitude between 300 km and 1,000 km |
| Orbital Period | Displays the recalculated orbital period in minutes |
| Orbit Radius | Displays the recalculated orbital radius in kilometers |
| Mission Information | Identifies the FireSAT project and its author |

#### C. Keyboard Navigation Controls

The application also supports keyboard-based camera navigation.

| Keyboard Input | Action |
|---|---|
| `1` | Track FireSAT-1 |
| `2` | Inspect the simulated wildfire target |
| `3` | Inspect the ground station |
| `4` | View the regional mission overview |

#### D. Interactive Visualization Features

The interface works alongside the CesiumJS visualization environment to provide several dynamic features:

* Real-time satellite movement along the simulated orbital trajectory.
* Dynamic wildfire marker coloration based on observation detection.
* Satellite-to-wildfire observation connection when detection conditions are satisfied.
* Moving sensor footprint visualization.
* Continuously updated target distance and elevation angle.
* Accelerated simulation time to demonstrate satellite orbital movement.

These interactive features allow users to explore the relationship between satellite orbital parameters, sensor visibility, and ground-based observation targets.


## 4. Supporting Documents
### Demonstration

The FireSAT application is designed to be demonstrated through an interactive web browser.

The demonstration allows reviewers to:

* View Earth in a 3D Cesium environment.
* Observe FireSAT-1 moving along its orbital trajectory.
* Identify the simulated wildfire target in California.
* Observe the satellite's sensor footprint.
* Monitor changes in target distance and elevation angle.
* Observe the TARGET DETECTED status when detection conditions are satisfied.
* Navigate between satellite, wildfire, ground station, and overview camera positions.
* Modify orbital altitude and observe the resulting orbital changes.
* Enable or disable sensor monitoring and 3D buildings.

### Documention + Visualizations

Useful visuals for this application:

![Orbital Trajectory](images/firesat_orbit.png)

![Geospatial Analysis](images/geospatial_analysis.png)

![Target Detected](images/target_detected.PNG)

![Mission Event Log](images/mission_event_log.PNG)

### Conclusion

The FireSAT Computer-Aided Space Mission Analysis Application demonstrates how CesiumJS can be used to develop an interactive environment for exploring satellite orbital motion and Earth-observation mission concepts.
By integrating orbital mechanics, geospatial analysis, sensor visibility calculations, and 3D visualization, the project provides a practical demonstration of the relationship between spacecraft positioning and ground-based observation targets.
Although the current application represents a conceptual simulation rather than a validated operational satellite mission, it establishes a foundation for future development involving more advanced orbital propagation, sensor modeling, ground station analysis, and real-world environmental data integration.