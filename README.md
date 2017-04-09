# Bioinformatics - place\_hash Documentation

## **Introduction to Research**\[1\]

This interdisciplinary research study cell-surface N-glycoproteins through LC-MS based shotgun proteomic tools, an important factor in stem-cell development. The stem-cell behavior is influenced by extra-cellular microenvironment through these proteins and this study attempts to understand the phenomena.

LC-MS based shotgun proteomics uses HPLC that deliver 1 nanoliter/minute constant flow. It operates under intensive atmosphere pressure \(100-1000 C\) for high resolution separation. Following this, it takes mere few minutes to derive million peptides from thousand protein through mass spectrometry analysis. It detects and quantifies entire proteome of all biological samples and helps with systematic study of human health and diseases.

## **Repository Overview**

Pertaining to the current research comprising the subset of overall research objectives, this repository contains the raw data for analysis. It also contains the relevant files and programs required to obtain the mouse’s final loop stat output. This discourse took immense research to determine the suitable programming language, file-format and tools for data analysis. Following the successful acquisition of results, it’s important to ensure the final results reliability and overall accuracy. For the same reason, all programming scripts incorporate embedded test cases with unit tests.

The scope of intended explanation leaves the technical aspects entailing the research and discuss information relevant to obtain stastical results using programming tools.



This is the readme file for the place\_hash branch. Here is how the stuff goes : 



-1. Refering to desktop/20161012/worm\_test directory, peptide files folder contains the splitted information about the peptide proteins\(34 files\). 



peptide files \(pdf\) ----&gt; peptide files xl \(excel format\) --after correction --&gt; txt\_files 



1. the txt\_files contains the files \(fi.txt for i=\(1..34\)\) which are the .txt versions for the s1 worm publication. So, the format.txt file tells the format for each file \(usually identifier = 1; before\_residual = 6; sequence = 7; after\_residual = 9\)



2. f\_worm.txt is fi.txt for i=\(1..34\) and eliminiating blank spaces. beforeLines = 4589, afterLines=2654 



3. run the prepare\_residual\_file.py, which is f\_worm.txt ------&gt; residual.py -------&gt; f\_worm.txt\_before\_hash.txt. This python script convert the fi.txt to the fi\_before\_hash.txt \(&lt;identifier&gt; &lt;before\_residual&gt;.&lt;sequence&gt;.&lt;after\_residual&gt; &lt;peptide\_stat&gt; &lt;peptide\_end&gt; &lt;no\_of\_glyco\_sites&gt; &lt;first\_site&gt; &lt;second\_site&gt;\)



4. Now f\_worm.txt\_before\_hash.txt ---------&gt; place\_hash.py -------------&gt; f\_worm.txt\_after\_hash.txt . Lines = 2641



5. Few identifiers have the appended WormPep ID such as "CE22235". To remove them : 

    

    f\_worm.txt\_after\_hash.txt ----&gt; correct\_identifier.py -----&gt; f\_worm.txt\_after\_hash\_only\_first.txt





5. Run the command to eliminiate duplicate entries : 

     cat f\_worm.txt\_after\_hash\_only\_first.txt \| uniq \| sort &gt; f\_worm\_uniq\_after\_hash\_only\_first.txt Lines = 1868

     

6. fasta\_file + f\_worm\_uniq\_after\_hash\_only\_first.txt -----------&gt; find\_glyco\_pep.cpp ---------------&gt; peptide\_worm\_output.txt \(&lt;Identifier&gt; &lt;found sequences NX\(!P\)S/T&gt;\) Lines = 809



7. run this command 

    1. awk '/not\_found/{print $1}' peptide\_worm\_output.txt &gt; names.txt

    2. cat names.txt \| xargs -n1 -I {} sed -i.txt '/{}/d' peptide\_worm\_output.txt 

    

    This will remove the entries in peptide\_worm\_output where seq is not\_found. The resulting file would be peptide\_worm\_output.txt.txt. Remove the extra txt.



8. Run tests 

To gather all tests use this bash command : ls \| grep "\_test.py$"





9. peptide\_worm\_output.txt -----&gt; remove\_extra\_seq.py -----&gt; peptide\_worm\_output\_after\_removeextra.txt

This program has removed the duplicated sequences for each protein. Lines = 621





10. afterwards, use the script script\_for\_f\_all\_description.txt to obtain a f\_all\_description file.



11. worm\_loopstat\_input2 -----&gt; script\_for\_worm\_loopstat\_input2\_new.txt ----&gt; worm\_loopstat\_input2\(refined\)

This script is removing the 'o' or 'i' entries from the loopstat input2. in addition it's also changing second column len=x =&gt; x





9. Now worm\_loopstat\_input2 + f\_all\_descriptions.txt -------&gt; prepare\_worm\_loopstat\_output1.py ----&gt; worm\_loopstat\_input1.txt



10. Now we have got both worm\_loopstat\_input1 and worm\_loopstat\_input2. So the final solution is to input them in loopstat to obtain the ultimate worm output.



11. Then, worm\_loopstat\_input1 + worm\_loopstat\_input2 ----&gt; loopstat code -----&gt; worm\_loopstat\_output1 + worm\_loopstat\_output2

&lt;---work over here for worm--------&gt;



