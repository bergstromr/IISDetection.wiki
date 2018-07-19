AutoEEGbaselineTest runs the spike/seizure/abnormal detection algorithm
uses scripts Set_threshold_baselining, Decomp_LineLength_JONES, DefineEvents, and CreateStructureBaselining
input: structure with EEG signal
output: structure with events (see CreateStructureBaselining)

jprbCompareFigure builds the pieces of figure 2 of the manuscript: the ROC plot things (2A&B) and the agreement plots of events (2E).

jprbConfusionMatrix builds the confusion matrices (2B and 2D).

jprbDisagree plots disagreement events (2F)
