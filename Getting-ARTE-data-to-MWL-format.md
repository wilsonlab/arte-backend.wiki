Compile arte_to_mwl in src/extract directory in ARTE-backend.

Use the python file arteextract.py to run arte_to_mwl. This script avoids having to run the converter for each tetrode separately. In the script, make sure to change the path for your arte_to_mwl program as well as for the data file you are using. Then you can run the python script like so:

>     python arte_extract.py -trodenames 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 -trodelabels 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 -lfpbanknames 0 1 2 3 -trodelabelprefix march

trode names and lfp bank names are the names given in the arte_session file. Trode labels and trode label prefix will both be in the names of the folders/files for each individual tetrode. Your .data file should be converted to .tt.

As I do not have any position (.p) or eeg data (.eeg) I am not sure how to convert those. Stay tuned...

