# getRNADuplex
It takes two RNA/DNA strings and calculates an RNA duplex using Vienna RNAduplex.

  ```
getRNADuplex<-function(ref_seq,target_seq){
  ref_seq <- gsub("T","U",ref_seq)
  target_seq <- gsub("T","U",target_seq)
  input_data<-c(paste('>ref', sep=''), as.character(ref_seq), paste('>test', sep=''), as.character(target_seq))
  input_file<-'temp-miRNA-seq.fa'
  unlink(input_file)
  file<-file(input_file)
  writeLines(input_data, file)
  close(file)
  energy<-system('RNAduplex < temp-miRNA-seq.fa', intern=T)[3]
  #energy <- substr(energy,nchar(energy)-10,nchar(energy))
  #energy<-gsub("\\(", "\\*", energy)
  #energy<-gsub("\\)", "\\*", energy)
  #energy<-strsplit(energy, "*", fixed=T)[[1]][2]
  #energy<-as.numeric(energy)
  return(energy)
}
  ```
Example: **ref_seq** `TCAGTGCACTACAGAACTTTGT` and **target_seq** `CATGACTATGAGGTCACATGTGCTGCGGTGTGTGCGG`. The output is `.((.((((.((((..(((((((&.)))))))....)))).)))).)).   1,22  :   7,31  (-13.10)`.

***

# getEnergy
It takes a duplex output and returns only energy values.

  ```
getEnergy<-function(duplex){
  as.numeric(gsub("\\)","",substr(duplex,regexpr("-",duplex),nchar(duplex))))
}
  ```

***


# getDuplexEnergy
It takes two RNA strings and calculates an RNA duplex using Vienna RNAduplex.

  ```
getDuplexEnergy<-function(ref_seq,target_seq){
  input_data<-c(paste('>ref', sep=''), as.character(ref_seq), paste('>test', sep=''), as.character(target_seq))
  input_file<-'temp-miRNA-seq.fa'
  unlink(input_file)
  file<-file(input_file)
  writeLines(input_data, file)
  close(file)
  energy<-system('RNAduplex < temp-miRNA-seq.fa', intern=T)[3]
  #energy <- substr(energy,nchar(energy)-10,nchar(energy))
  #energy<-gsub("\\(", "\\*", energy)
  #energy<-gsub("\\)", "\\*", energy)
  #energy<-strsplit(energy, "*", fixed=T)[[1]][2]
  #energy<-as.numeric(energy)
  return(energy)
}
  ```


