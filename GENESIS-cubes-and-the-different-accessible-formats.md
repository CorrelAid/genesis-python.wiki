# GENESIS export format: example of data/cubefile request
The example can be found [here](https://www-genesis.destatis.de/genesis/misc/Datenexport_en.pdf).

- Rows beginning with an entry of 'D' should be only of interest to us. 
- The first of these rows contains at second entry the code of the requested cube. 
- The second of these rows contains at the second entry the code of the statistics, which corresponds to the first five numbers in the code of the requested cube. (How are these related with the [EVAS](https://erhebungsdatenbank.estatistik.de/eid/evas.jsp) codes?)
- The following rows contain the classifying (abbreviated) variables.
- The row after `K;DQZ;NAME;ZI-RHF-BSR;ZI-RHF-ACHSE` contains the time-identifying variable.
- Finally, the last row in the header specifies the value variable.
- When loading the metadata, the contents with regard to the codes/abbreviations can be accessed. 

