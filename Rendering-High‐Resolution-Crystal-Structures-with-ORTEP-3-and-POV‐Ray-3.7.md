## What is ORTEP 3

ORTEP 3 is a chemistry software package used to process crystallographic information, refine crystal structures, and create publication-quality graphics to illustrate scientific manuscripts. You can export graphical information in multiple file formats using ORTEP 3.

## What is POV-Ray 3.7

POV-Ray 3.7 is an application for creating high-quality graphics based on the ray-tracing technique. It is used for a wide range of documents, including scientific manuscripts.

In this guide, you will find the information on how to:

- upload a crystal structure into ORTEP 3
- create a preliminary template of the illustration 
- export the illustration template into POV-Ray 3.7
- plot the high-resolution image based on the template 

## Why Present X-ray Crystallographic Information in the Graphic Format?

### Summary

X-ray crystallography provides information about the atom types and crystal structures, allowing to determine interplanar distances and unit cell types, as well as unit cell weights and compound densities. There is a wide range of applications available to view and draw crystal structures.

### Detailed Overview

The crystal structure is usually necessary to understand the study's findings in inorganic, organometallic and protein-related biological chemistry. ORTEP 3 software allows to import and analyze crystallographic information used to corroborate scientific findings, such as reaction pathways.
POV-Ray 3.7 can manipulate imported graphic information, creating high-quality illustrations. In this guide, you will find information pertaining to rendering crystal structures with POV-Ray 3.7. 

### Example

![Illustration6.](https://github.com/elapsheva/tech_writing/blob/main/Illustration6.png)


**Figure 1.** The crystal structure of 9,10-diiodo-1-carba-7-phosphadodecaborane rendered using POV-Ray 3.7 (Zakharin et al. 2001)


## How to Use POV-Ray to Plot Publication-Quality Structures Imported From ORTEP

### Table of Contents

1. [Uploading the crystal structure into ORTEP 3 and editing it](#uploading-the-crystal-structure-into-ortep-3-and-editing-it)
2. [Writing the POV-Ray file](#writing-the-pov-ray-file)
3. [Plotting the crystal structure with POV-Ray](#plotting-the-crystal-structure-with-pov-ray)

### Uploading the Crystal Structure into ORTEP 3 and Editing it

In this section, we will upload a crystal structure into ORTEP 3 and perform the preliminary editing.

#### Prerequisites

ORTEP 3 must be installed on your PC, and you must have the .cif file of the target crystal structure available.

#### Steps

1. Open the ORTEP 3 window.
2. Click **Files** on the top ribbon and select **Open File**.
3. Navigate to the .cif file location and click **Save** (**Figure 2**).

![Illustration5.](https://github.com/elapsheva/tech_writing/blob/main/Illustration5.png)


**Figure 2.** The crystal structure of chlorophyllonic acid A methyl ester rendered in ORTEP 3 (Yamamoto et al. 1992)

4. Drag the cursor with the left mouse button to position the structure at the desired angle.
5. If there are any atoms you wish to remove from the final image, go to **Contents** on the top ribbon and click **Exclude Options...** to delete the atoms.

### Writing the POV-Ray file

In this section, you will find instructions for exporting the crystallographic data as a POV-Ray file. You will also find instructions for modifying appearances of atom types.

#### Prerequisites

Steps 1-3 of the previous section must be completed, and the crystal structure must be positioned at the desired angle in the ORTEP 3 window.

#### Steps

1. Click **Style**, then choose **Set Element Style** from the drop-down menu.
2. In the following menu, select any element type except Hydrogen (**Figure 3**).


![Illustration7.](https://github.com/elapsheva/tech_writing/blob/main/Illustration7.png)


**Figure 3.** The element type selection window in ORTEP 3


3. Click **Modify** to open the **Ellipsoid Properties** window. 
4. Under **Ellipsoid Type**, select **Principal+Boundary** (**Figure 4**).



![Illustration8.](https://github.com/elapsheva/tech_writing/blob/main/Illustration8.png)

**Figure 4.** Setting ellipsoid types in ORTEP 3 

5. Click **OK**.
6. Repeat steps 1-5 for every element type except Hydrogen.
7. Repeat steps 1-5 for Hydrogen, but select **Sphere** under **Ellipsoid Type** on step 4.
8. Click **File**, then select **Write POV-Ray file** from the drop-down menu.
9. Select **ORTEP ellipsoids** in the pop-up window.


![Illustration9.](https://github.com/elapsheva/tech_writing/blob/main/Illustration9.png)

**Figure 5.** Selecting the crystal structure style for POV-Ray 3.7 interface 

10. Click **OK**.
 
### Plotting the crystal structure with POV-Ray

In this section, you will find instructions for plotting and modifying the crystal structure. For the purposes of this guide, the new .ini file will be created to improve graphics quality.

#### Prerequisites

The steps for exporting a POV-Ray file from the previous section must be completed. POV-Ray 3.7 must be installed on your computer.

#### Steps

1. Open the POV-Ray 3.7 window.
2. Click **File**, then select **Open File..." from the drop-down menu.
3. The file of interest has a name "ortep.pov" by default. Navigate to the file and click **Open**.




![Illustration10.](https://github.com/elapsheva/tech_writing/blob/main/Illustration10.png)


**Figure 6.** Opening the exported file in POV-Ray 3.7

4. In the main window of POV-Ray 3.7, change background color under **background** from **Black** to **White** (**Figure 7**).





![Illustration11.](https://github.com/elapsheva/tech_writing/blob/main/Illustration11.png)



**Figure 7.** Replacing the background color in POV-Ray 3.7




5. Next, change bond texture (under **Bond_Texture**), hydrogen bond texture (under **HBond_Texture**), equator texture (under **Equator_Texture**), and hydrogen atom texture (under **Texture_H**) colors from **White** to **Black** (**Figure 8**). Any atom and bond colors can be changed in the main window. To select custom colors, visit the POV-Ray color chart (https://www.buckosoft.com/~dick/pov/colors.php), click on the color of choice to view its encoding, and replace the color in the corresponding line. For example, if you wish to change the color of nitrogen atoms on the final illustration, change the color under **Texture_N**. 





![Illustration12.](https://github.com/elapsheva/tech_writing/blob/main/Illustration12.png)



**Figure 8.** Replacing the bond texture, equator texture and hydrogen atom texture in POV-Ray 3.7


6. To improve the picture quality, we will write a custom .ini file in this guide. POV-Ray .ini files are typically located in C:\Users\...\Documents\POV-ray\3.7.  Find the folder containing .ini files by clicking the **Ini** button on the top ribbon.

7. Using **Notepad**, write the custom text file (see **Figure 9**). Save it as res1600.ini in the folder with other .ini files. 

![Illustration13.](https://github.com/elapsheva/tech_writing/blob/main/Illustration13.png)

**Figure 9.** The text of the custom .ini file



8. In the main window of POV-Ray 3.7, click **Ini** on the top ribbon. 

9. Click **Browse** and select "RES1600.INI" under **Name** (**Figure 10**).


![Illustration14.](https://github.com/elapsheva/tech_writing/blob/main/Illustration14.png)

**Figure 10.** Selecting the .ini file 


10. Click **Render**. A preview of the picture with file location will appear on the screen.


## Result

The high-quality depiction of the crystal structure will now be available to use in presentations or publications. Consider labeling the atoms using **Microsoft Power Point** or another application.  


![Illustration15.](https://github.com/elapsheva/tech_writing/blob/main/Illustration15.png)


**Figure 11.** The crystal structure of chlorophyllonic acid A methyl ester rendered in POV-Ray 3.7 (Yamamoto et al. 1992)


## Reference list

L. I. Zakharkin, G. G. Zhigareva, K. A. Lysenko, M. Yu. Antipin, and P. V. Petrovskii. 2001. "Electrophilic Iodination of 1-Carba-7-phosphadodecaborane. Molecular and Crystal Structure of 9,10-Diiodo-1-carba-7-phosphadodecaborane." _Russian Journal of General Chemistry_ 71:196–200

Ken'ichi Yamamoto, Kanzo Sakata, Naoharu Watanabe, Akihito Yagi
, Linda S. Brinen, Jon Clardy. 1992. "Chlorophyllonic acid and methyl ester, a new chlorophyll a related compound isolated as an antioxidant from short-necked clam, _ruditapes philippinarum_." _Tetrahedron Letters_ 33(18):2587–2588

