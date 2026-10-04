# **Need statement**

CURRENT AIR DRY CLAY 3D PRINTING METHODS SUFFER FROM SHRINKAGE CRACKING,HIGH COST,AND NOZZLE CLOOGING DUE TO PREMATURE DRYING,AS WELL AS STRUCTURAL ISSUES LIKE LAYER SLUMPING.THERE IS A NEED TO DESIGN AND DEVELOP AN AFFORDABLE, HIGHLY PRECISE 3D PRINTER THAT CAN ACCURATELY CONVERT DIGITAL 3D MODELS INTO PHYSICAL AIR-DRY CLAY OBJECTS WHILE MAINTAINING STRUCTURAL INTEGRITY DURING AND AFTER THE BUILD PROCESS.




# _**QUESTIONS AND ANSWERS**_

1 | How can the printer make complex clay shapes accurately? |

Ans- By coordinating X, Y and Z movements with controlled clay extrusion.

2 | How can the printer stop earlier layers from getting deformed? | 

Ans- By controlling layer height, extrusion rate, speed and clay viscosity.

3 | What printing speed can be used without damaging the layers? | 

Ans - About 5–30 mm/s.

4 | How can the printer reduce clay wastage? |

Ans- By controlling clay feeding and extrusion according to the required path.

5 | How can irregular clay flow due to air gaps be prevented? |

Ans-  By removing air from the clay and keeping the material supply continuous

6 | How can printer maintenance be made easier? | 

Ans -By making the nozzle, feed system and mixing chamber easy to clean.

7 | How can the printer print different shapes properly? |

Ans- By adjusting the extrusion and movement settings according to the shape.

8 | How much clay should the material chamber hold for a small prototype? |

Ans- About 2 kg of clay.

9 | How can enough pressure be produced to move thick clay? |

Ans - By using a suitable piston or auger with the correct motor and transmission.

10 | How can extrusion pressure be produced for very thick clay? |

Ans- By using a motor-driven piston or auger that can produce enough pushing force.

11 | What nozzle size can be used while maintaining proper clay flow? |

Ans- Approximately 2–6 mm.

12 | How does the printer convert a 3D model into nozzle movements? |

Ans- Slicing software converts the model into G-code, which the controller follows.

13 | How can the printer require less maintenance?
 
Ans- By using durable parts and making the nozzle and clay path easy to clean.

14 | Why use a clay 3D printer instead of a filament printer? |

 Ans -Clay printing is simple, cheaper, and can print ceramic or clay objects without filament.

15 | What should be the maximum power consumption? |

Ans- The maximum power consumption should be about 300 W.

16 | How does the printer make a 3D object from clay? |

Ans -It deposits clay layer by layer until the complete object is formed.

17 | How long should the printer work continuously without overheating? 

Ans- it should work continuously for about 2–4 hours.

18 | How can the printer be made safe for users? | 

Ans -By covering moving parts, insulating electrical connections and providing an emergency stop.

19 | What layer height should be maintained? |
 
Ans -A layer height of about 1–3 mm should be maintained.

20 | How can the printer continue after a temporary interruption? |

Ans- The controller can pause the movement and clay supply and then resume the printing process.




# _**3.2 BASIC SURVEY AND REQUIREMENTS:**_



_**1. BASIC SURVEY: **_

**Material:** Air-dry clay + controlled amount of water.

**Clay consistency:** Clay should be soft enough to flow but stiff enough to hold its shape.

**Feeding method:** Piston/syringe, screw/auger, or compressed-air system.

**Extrusion:** Continuous and uniform clay flow.

**Nozzle:** Suitable diameter according to required detail.

**Motion system:** X-Y-Z movement is required to deposit clay accurately.

**Control system:** A microcontroller controls motors and the extrusion process.

**Printing problem:** Excessive water can cause the deposited clay to lose its shape.

**Drying problem**: Uneven or rapid drying can cause cracks or deformation.

**Cost observation: **A simple piston-based system can be developed as a low-cost alternative to complex commercial clay printers.

**Project opportunity:** A compact, low-cost printer specifically designed for air-dry clay can be developed for educational and prototype applications.




_**2. REQUIREMENTS:**_


_**Mechanical requirements:**_

Aluminium/MDF/acrylic frame,
X-axis mechanism,
Y-axis mechanism,
Z-axis mechanism,
Linear rods/rails,
Lead screws,
Couplers,
Stepper motors,
Motor brackets,
Print bed,
Clay reservoir,
Piston,
Nozzle,
Flexible clay tube.



_**Electrical requirements:**_

Arduino/ESP32/STM32 controller,
Stepper motor drivers,
12 V/24 V power supply,
Stepper motors,
Limit switches,
Connecting wires,
Emergency stop switch,
On/off switch.

  

# _**3.3 IDENTIFYING CLIENT'S OBJECTIVES**_




_**Client's Objective:**_


1.To develop a low-cost 3D printer using air-dry clay.

2.To avoid the use of plastic filament as the primary printing material.

3.To print different 3D objects layer-by-layer.

4.To provide uniform and controlled clay extrusion.

5.To make the printer simple and easy to operate.

6.To use easily available and affordable components.

7.To achieve good dimensional accuracy for small and medium-sized objects.

8.To minimize clay wastage during printing.

9.To make the printer compact and easy to maintain.

10.To allow the printed object to dry and stabilize naturally after printing.




# _**PROBLEM DEFINATION VERSION 1.1**_. 



“Design and develop a low-cost, compact and easy-to-operate 3D printer that can deposit air-dry clay uniformly layer-by-layer to produce 3D objects with reasonable accuracy, while minimizing material wastage and allowing the printed object to dry naturally.”




#  _**IDENTIFY CONSTRAINTS**_


1.The total cost of the printer should not exceed ₹8,000.

2.The maximum build volume should be limited to 200 × 200 × 200 mm.

3.The layer height should be maintained between 1–3 mm.

4.The nozzle diameter should be between 2–5 mm.

5.The printing speed should not exceed 30 mm/s.

6.The power consumption should be limited to 300 W.

7.The printer should operate using a 12–24 V DC power supply.

8.The positioning accuracy should be within ±1 mm.

9.The clay reservoir should have a capacity of approximately 2kg.

10.The overall machine size should not exceed approximately 500 × 500 × 600 mm.


# _**PROBLEM DEFINATION VERSION 1.2**_

“Design and develop a low-cost air-dry clay 3D printer with a maximum cost of ₹10,000, build volume of 200 × 200 × 200 mm, printing speed below 30 mm/s, layer height of 1–3 mm, nozzle diameter of 2–5 mm, power consumption below 300 W, and positioning accuracy within ±1 mm.”



# _**ESTABLISH FUNCTIONS**_

1.The printer should prepare the air-dry clay to the required consistency.

2.The printer should store the prepared clay safely before printing.


3.The printer should control the flow of clay during printing.

4.The printer should extrude the clay through the nozzle.

5.The printer should move the nozzle along the X-axis.

6.The printer should move the nozzle along the Y-axis.

7.The printer should move the nozzle along the Z-axis.

8.The printer should deposit clay layer-by-layer according to the required shape.

9.The printer should support the printed object on the print bed.

10.The control system should coordinate clay extrusion and nozzle movement.

11.The power system should provide electrical power to the printer components.

12.The system should convert the digital 3D model into a printable toolpath.

13.The system should allow the printed clay object to dry naturally.

14.The system should maintain the shape and stability of the final object during drying.

15.The printer should feed the clay toward the nozzle.


# _**PROBLEM DEFINATION VERSION 1.3**_

“Design and develop an air-dry clay 3D printer that can prepare, store, feed, and control the flow of clay, extrude it uniformly through a nozzle, move accurately in X, Y, and Z directions, and deposit clay layer-by-layer to form a 3D object, followed by natural drying and stabilization.”






