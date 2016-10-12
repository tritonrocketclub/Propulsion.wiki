# Overview

The nozzle features an aluminum carrier, retainer, skirt, phenolic insulation, and graphite throat. The purpose of choosing these materials are dependent on proven engineering methods from previous rocket launches, such as the O-launch.
The aluminum carrier, retainer, and skirt are chosen to withstand the stress from the propellant. The phenolic provides the nozzle with insulation to prevent any heat from escaping from the system. The graphite provides a very consistent throat diameter to reduce fluctuations in thrust from an increasing throat diameter


# Geometry

The nozzle consist of five different components to ease manufacturing and maximize thrust. The nozzle converges from a diameter of 7.5-inches to 2.24-inches at 25 degrees, and diverges back to the same starting diameter at 15 degrees. Equations that were used to calculate the geometry includes area of an annulus and excel spreadsheets equations.

## Aluminum Carrier
[[https://github.com/tritonrocketclub/Propulsion/blob/master/Users/blieu/Images/Carrier.PNG]]

The aluminum carrier is responsible for holding all the pieces of the nozzle together and withstand stress once the grains are ignited. This nozzle is 6.75-inches in length: 5-inches reserved for the phenolic, 1.75-inches for a continuous smooth contour. As shown above, the aft region of the nozzle is 7.5-inches in diameter, with an additional 0.5 inches overhang from the rear end, to make contact with the aluminum tube housing the propulsion payload. 1/2-inches are in contact with the housing. The rear region of the nozzle is 6.5-inches in diameter, with a thickness of 0.37-inches, to satisfy the aluminum retainer's design requirements: 1/2-inch thickness, O ring fit, and make contact with housing. It is also important to note that starting where the phenolic will be placed, a 15 degree divergence is present.

Two main concerns when designing the aluminum carrier is to have a good fit and a smooth contour for the propellant mass flow while ensuring that each part does not fail under any load. From previous rocket launches, a minimum 1/4-inch fit for each component was chosen and thickness is calculated based on the annulus area equation, A = pi(R^2-r^2). Using the mechanical properties of aluminum(tensile strength: 40,000 psi), divide 66,000, the factor of safety weighted force on the nozzle(Chamber Pressure * Cross Section * Safety Factor * Earth's Gravitational Constant) by the tensile yield strength(40,000) to get 1.65-inch^2, the minimum area for the annulus. Note: remember to use a Factor of Safety(FS) of 2. Using the known outer diameter(OD) of the carrier, 7.5-inches, the minimum inner diameter(ID) is 7.2-inches.

## Phenolic

[[https://github.com/tritonrocketclub/Propulsion/blob/master/Users/blieu/Images/Phenolic.PNG]]

The phenolic serves as a heat conductor to maximize the kinetic energy of propellant products going out of the exit plane. The phenolic is 6.3-inches in length: 4.3-inches reserved for the graphite, 2 inches for a smooth contour. The aft region of the phenolic has a 7-inch diameter, with a 25 degree convergence. Shown above, the aft end diameter increases to 7.5-inches in diameter with a 1/2-inch contact with the housing. The rear end has a 5.8-inch diameter, with a 15 degree divergence from where the graphite slot end. The thickness of this piece is 1/2-inch.

One of the major problems to consider when designing the phenolic is to ensure that there is enough phenolic to insulate the heat within the nozzle. To determine the required minimum length of phenolic, the environment and material capabilities should be analyzed.


## Graphite

[[https://github.com/tritonrocketclub/Propulsion/blob/master/Users/blieu/Images/Graphite.PNG]]

When choosing a material for the nozzle's throat, one of the most important properties is it's resistance to "heat erosion." Graphite is known primiarly for its heat conductivity(due to its delocalized electrons), and from studies and proven past launches, graphite is chosen as the material for the nozzle throat The graphite serves to keep a consistent throat diameter during burning time. The aft region converges at 25 degrees until a throat diameter of 2.26-inches, and diverges at 15 degrees until the rear end. The graphite is 4.3-inches in length, and 1.26-inches thick at the throat region.

The graphite is encompass some converging and diverging areas of the nozzle. Having too little graphite at the throat region would cause it to fail.

## Aluminum Retainer

[[https://github.com/tritonrocketclub/Propulsion/blob/master/Users/blieu/Images/Retainer.PNG]]

The aluminum retainer serves to hold an O-ring in place to prevent any gas leakage from the ignited grains. The retainer is 2.5-inches in length: 0.234-inches reserved for O-Ring. This piece contacts the housing with 2.2-inches. The retainer has a thickness of 1/2-inches.

## Aluminum Skirt

This piece can be neglected but was included to create an exit diameter of 7.5-inches. This exit diameter is done to follow the defined geometry of the phenolic. 