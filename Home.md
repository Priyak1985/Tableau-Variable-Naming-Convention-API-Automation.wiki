* Introduction 

This page will discuss an original concept of how to design Tableau report contents in a very simple yet efficient manner which would make future maintenance of the contents exceptionally easy. 
The concept originates from the simple naming guidelines that coders follow while coding in any language. He/She prefixes the variables used inside the code to identify the data types very easily. We inherit the same idea in a reporting framework and expand on the same.
 We first introduce a robust naming convention for creating Tableau calculations. Once we have created every calculation by this standard,we go on to introduce a Tableau folder structure which would logically group the data source fields as well as calculations built on top of them. 

* Details of The Naming Convention

The two major field identifiers within tableau are the "Dimension" and "Measure". The proposed variable structure is as follows:

*** Dimension Pane
 1. Source Dimensions: The original database columns that the report connects to. The fields should be kept at its original form and no renaming of the database fields should ideally occur.

 2. Internal Calculations: Any non numeric calculation variables that are not used in any tableau worksheets directly. Instead they are referred by other calculations. Hence the name Internal. While creating an internal calculation, one must use the prefix 'Calc_' in the name of the variable. Also, if the calculation happens to use any of the 'level of Detail' keywords, such as 'Include' or 'Fixed', One would need to use the prefix 'Calc_LOD_' and 'Calc_LODF_' respectively. The letter 'F' in 'Calc_LODF_'  identifies those variable which use the keyword 'Fixed' in the formula specifically. The merits of such detailed naming standards will be discussed in the subsequent sections.

 
 3. Visualization Facing Calculations: Tableau calculations that are used directly in the visuals fall in this third category. The name of the variables will therefore be exactly the way once would like to appear on the charts. There is one finer detail introduced here. In cases wherein a 'LOD' calculation has to be used in a visualization: instead of using them directly in a worksheet, create an internal calculation (with the right naming standard) first with the formula. Then, create a variable that would just have the name of the internal variable you just created.In this way, one could keep track of the number 

Once we have created the dimension calculations abiding to the above standards, we could now group them logically within tableau within three major folders. The attached screen shot illustrates how to achieve it.



