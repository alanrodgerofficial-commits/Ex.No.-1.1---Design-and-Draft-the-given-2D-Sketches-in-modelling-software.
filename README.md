# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.
## DATE: 01/10/2026
## NAME: Alan Rodger A
## REFERENCE No.: 26014503

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE

### STEP 1: Create a New Sketch and Construction Reference

Click Create Sketch and select the XY Plane.

Select the Line tool (L) and enable Construction mode (X).

Draw a vertical construction centerline passing through the origin.

Draw horizontal construction lines to mark key height positions relative to the main center origin:

Top Center: Vertical offset of 65 mm above the center origin.

Side Centers: Vertical offset of 26 mm below the center origin.

Bottom Center: Vertical offset of 26 mm + 24 mm = 50 mm below the center origin.

Add horizontal construction dimensions for the side centers: 47 mm left and right of the vertical centerline.

### STEP 2: Draw Central Geometry

Switch back to normal lines (X to toggle off Construction).

**Central Pitch Circles & Slots:**

Draw two concentric reference circles from the main center: Ø40 mm and Ø66 mm.

Create the internal cutout feature with internal rounded slots of radius R6 mm arrayed centrally around the Ø40 mm / Ø66 mm reference geometry using Circular Pattern.

<img width="311" height="495" alt="Screenshot 2026-11-29 102203" src="https://github.com/user-attachments/assets/3b8ac185-646c-4e06-b1dd-b9a642424bdf" />


### STEP 3: Draw Top, Bottom, and Side Circular Hubs

**Top Circles:**

Center at (0, 65):

Inner hole: Ø20 mm

Outer arc/circle: Ø32 mm (Radius 16 mm)

**Bottom Circles:**

Center at (0, -50):

Inner hole: Ø10 mm

Outer arc/circle: Ø20 mm (Radius 10 mm)

**Left & Right Side Circles:**

Centers at (-47, -26) and (47, -26):

Inner holes: Ø7 mm (Radius 3.5 mm / labeled as R7 on inner circle)

Outer arcs/circles: R10 mm (Ø20 mm)

### STEP 4: Add Connecting Tangent Arcs

**Upper Outer Arcs:**

Use the 3-Point Arc or Circle tool to draw arcs connecting the top outer circle (Ø32) to the central body region on both sides.

Apply a Tangent Constraint between each arc and the adjacent circles/arcs.

Dimension both upper connecting arcs to R64 mm.

**Lower Outer Arcs (Side to Bottom):**

Draw arcs connecting the side outer circles (R10) to the bottom outer circle (Ø20).

Apply Tangent Constraints to all intersections.

Dimension both lower connecting arcs to R20 mm.

**Mid Outer Arcs (Side to Central Body):**

Connect the side outer arcs (R10) upward towards the main body with arcs of R20 mm, maintaining Tangent relationships on both sides.
<img width="295" height="467" alt="Screenshot 2026-11-29 102212" src="https://github.com/user-attachments/assets/65c3221e-9c5a-4c05-be0a-29e30abcfcbf" />


### STEP 5: Trim and Finalize

Select the Trim tool (T).

Trim away all internal overlapping circular arc segments so that only the outer boundary and specified inner profile holes remain.

<img width="250" height="325" alt="Screenshot 2026-11-29 102218" src="https://github.com/user-attachments/assets/9b52b325-4d8f-49a8-b1db-1c04d2f2460c" />


### STEP 6:

After finishing the sketch use finish sketch option to finalize the sketch.

<img width="383" height="217" alt="Screenshot 2026-11-29 102223" src="https://github.com/user-attachments/assets/f6f7b296-85f0-400c-9fb0-22f0b21c7bdc" />


### STEP 7:

After finishing the sketch switch to drawing mode to plot the sketch in ISO standard.

<img width="375" height="417" alt="Screenshot 2026-11-29 102230" src="https://github.com/user-attachments/assets/ebb6d845-70db-43c6-a864-fb98324be68a" />

<img width="567" height="636" alt="Screenshot 2026-11-29 102237" src="https://github.com/user-attachments/assets/ea6a5bbc-273e-4a10-b90b-2e5a08596dd6" />


## SKETCHS
![image](https://user-images.githubusercontent.com/113594316/198208087-87ed794e-5f1c-4583-82e0-f29699dfc305.png)

## OUTPUT

<img width="1497" height="1051" alt="Technical Engineering Drawing Title Block" src="https://github.com/user-attachments/assets/c24d263c-ae3c-4a01-bd89-06824891b05d" />


## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
