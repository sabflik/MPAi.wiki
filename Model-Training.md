Model Training

Developer's Note: This section has been copied verbatim from a prior version of MPAi, and was written by Shawn, (YsqEvilMax) the developer at the time. This is no longer being updated or verified, however, no changes have been made to this aspect of MPAi during our revision.

This section is only for those advanced users/developers who are familiar with HTK and want to train their own language model.

To train the Maori language model efficiently and successfully, I wrote some scripts to do the training automatically and also organised them into a folder named HTK. Before this, I have suffered a lot from reading the heavy HTK book and others' training diaries. I believe that it is meaningless to do the repetitive work again and again; therefore, I made these scripts in HTK folder and hope they can make your life easier!

Please DON'T change any code on the scripts in HTK folder unless you have background knowledge about writing batch and perl scripts.

Organisation

Important: successful training relies heavily on folder organisation, therefore, please do not move the folders/files or change their names.

Original (They are necessary and should be there by default)

HTK/Batches/ ---- contains all the batch files, which can help you automatically train a language model.
HTK/Dictionaries/ ---- contains lexicon.txt, which defines all the words in your dictionary as well as their
pronunciation. These words need to be sorted alphabetically.
HTK/Grammars/ ---- contains the Grammar.gram file to let you define the grammar for recognition.
HTK/HMMs/ ---- contains the language models you have trained, initally only have hmm0 and hmm4.
HTK/Params/ ---- contains the parameters you will use in the training process.
HTK/Perls/ ---- contains all the perl scripts.
HTK/Tools/ ---- contains all of the tools compiled from HTK.
Created (They are automatically created during the training process)

HTK/Evaluations/ ---- contains the results of language model evaluations.
HTK/MFCs/ ---- contains all of the MFC files, which have the HTK-readable information of an audio recording.
HTK/MLFs/ ---- contains all of the MLF files, which have the important output from HTK.
Usage

The "%HTK%Batches" folder is your workbench, which contains all the batch files that you need to train your own language model.

Notice: This HTK folder is generated for MPAi specifically. If you want to create your own language model, please provide your training recordings and lexicon dictionary (replace "%HTK%Dictionaries\lexicon.txt" with yours). The files in "%HTK%HMMs/hmm0" and "%HTK%HMMs/hmm4" will need to be adjusted accordingly.

‘DataPreparer.bat’ is the batch file used to create the grammar files, dictionaries, .mfc files, and .mlf files which are necessary in order to generate HMMs. It needs the address of the audio recording as the input, whose name is in the format of "xxx-xxx-content-xxx.wav".

‘HMMGenerator.bat’ is the batch file used to generate all the HMMs starting from 0 to 15 by itself.

‘ModelEvaluator.bat’, it needs the address of the audio recording as input and after evaluation, it stores results of static recognition (used by MPAid) in "%HTK%Evaluations".

‘Livetest.bat’ is the batch file used for live recognition, just double click it and start the live testing of the created HMMs.

‘RecordingRenamer.bat’ is the batch file that renames the old recording as follows: R001M → oldfemale-word-hau-R001M. You can change the mapping between old and new names by editing the hex table in the relevant perl script.