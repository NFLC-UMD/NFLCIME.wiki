# NFLCIME 1.1 Development Plan

1. Refactor directory structure
NFLCIME has a relatively flat file system. During this phase of the project we will separate the core JavaScript files from the data files (keyboard mappings and keyboard UIs). 

2. Create working examples
NFLCIME will have at least four examples
  + A simple textarea supporting multiple language selection via a select box
  + Multiple textareas that are hardcoded to support a specific language
  + An Ext JS 4 app with TinyMCE 4, the ICE version control plugin, and language switching
  + An Ext JS 5 app with TinyMCE 4 and the ICE version control plugin, and language switching

3. Migrate changes from Bloom
Areas of the NFLCIME core were modified to support the UMD Bloom project. Unfortunately, these changes broke the simple textarea examples. Changes from Bloom will be carefully merged back into NFLCIME, and modified as required to not break the textarea use-cases.


 


