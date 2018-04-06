%% EEG Analysis steps created by Alondra Chaire 
% Pre-processing EEG data 
% 1.1) Creating layout & rearranging event structures 
% 1.2) Filtering continuous data                             % alldata
% 1.3) Run seperate .m file (extract_epochinfo.m)  
% 1.4) Epoch all conditions & downsample (250Hz)             % data_raw_wtrials & data_raw (250Hz)
% 1.5) ICA & component rejection                             % comp [SAVE] & A_filt_data_clean
% 1.6) Interpolate bad channels                              % filt_data_clean
% 1.7) Re-reference (LM & RM)                                % cfg_filtreref [SAVE] (B_cleanICA)
% 1.8) Artifact trial rejection                              % [SAVE] (C_preprocessed_data.mat) & [SAVE] (rejected_trials)
% 1.9) Epoch into different conditions                       % [SAVE] individual epochs
% Compute ERPs
% 2.1) Define trials into different conditions
% 2.2) Plot ERPs
% TFA
