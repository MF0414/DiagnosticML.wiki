# Data Description & Context
**Note About the Data:**
The data available came in the form of two data sets. A set of data from 1992 in which cellular shape and chemical characteristics were considered. And then a set from 1996, in which cellular shape appears to be the focus. These sets are mutually exclusive, patients from one are not found on the other.


**Introduction**
The term "benign" refers to a tumor, condition, or growth that is not cancerous. This means it is localized and has not spread (aka metastasize) to other parts of the body or invaded and destroyed nearby tissue. In general, a benign tumor or condition is usually not harmful and benign tumors usually grow slowly. They can usually be removed and in most cases they never come back. However, if a benign tumor is big enough, the size and weight can press on nearby organs, blood vessels, and nerves and thus cause problems.


The opposite of benign is malignant tumor. Malignant tumors are cancer, where the cancer cells can invade and damage tissues and organs near the tumor. Also, cancer cells can break away from a malignant tumor and enter the lymphatic system or the bloodstream. This is how cancer spreads from the original tumor to form new tumors in other parts of the body (aka metastasize).


**Attributes Description - 1992 Data Set**


* Sample Code Number: This is the unique and anonymous identifier for each patient.
* Clump thickness: Benign cells tend to be grouped in monolayers, while cancerous cells are often grouped in multilayer. (1 -10 Value)
* Uniformity of cell size/shape: Cancer cells tend to vary in size and shape. That is why these parameters are valuable in determining whether the cells are cancerous or not. (1 -10 Value)
* Marginal adhesion: Normal cells tend to stick together. Cancer cells tend to loose this ability. So loss of adhesion is a sign of malignancy. (1 -10 Value)
* Single epithelial cell size: Is related to the uniformity mentioned above. Epithelial cells that are significantly enlarged may be a malignant cell. (1 -10 Value)
* Bare nuclei: This is a term used for nuclei that is not surrounded by cytoplasm (the rest of the cell). Those are typically seen in benign tumors. (1 -10 Value)
* Bland Chromatin: Describes a uniform "texture" of the nucleus seen in benign cells. In cancer cells the chromatin tends to be coarser. (1 -10 Value)
* Normal nucleoli: Nucleoli are small structures seen in the nucleus. In normal cells the nucleolus is usually very small if visible at all. In cancer cells the nucleoli become more prominent, and sometimes there are more of them. (1 -10 Value)
* Mitosis: Mitosis is the most common form of cell division. (1 -10 Value)
* Class: 2 if the tumor was benign and 4 if the tumor was malignant.
	 	 	 	
Class distribution: Benign: 458 (65.5%), Malignant: 241 (34.5%)


NOTE: There are 16 instances of missing attributes, these entries will be omitted.
***

**Attributes Description - 1996 Data Set**
* ID Number
* Diagnosis: M for Malignant, B for Benign 	 	 	 	
* Radius: Mean of distances from center to points on the perimeter.
* Texture: Standard deviation of gray-scale values.
* Perimeter
* Area
* Smoothness: Local variation in radius lengths.
* Compactness: Perimeter^2 / area - 1.0
* Concavity: Severity of concave portions of the contour
* Concave points: Number of concave portions of the contour.
* Symmetry 
* Fractal dimension: "coastline approximation" - 1.

 	 	 	
Missing attribute values: none

Class distribution: 357 benign, 212 malignant


