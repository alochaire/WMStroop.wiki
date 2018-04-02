% will require extracted behavioral data_behav from logfile
% grabbing the data_behav from behav (from data_behav loaded) so it's easier to work with

folder_behav   = 'Z:\Projects\Khoi Vo\WMStroop Replication\Data\Analyzed\Behav_LogFiles';
load([folder_behav '\' (subjects {k}) '_WMStroop_Behav.mat'])
data_behav = behav.data; % grabbing the data_behav from behav (from data_behav loaded) so it's easier to work with

% new cell matrix to keep epoch info in
epoch_info = {'Task','PortCode','EpochType','EpochNum','TrialNum'};

% column headers to extract data_behav from, including the epoch type we are
% extracting (the types are user defined - call your epoch anything you
% want...)
cols.wm = {'wmCue_ID','ColorStim_ID','ProbeStim_ID'};
cols.cogload = {'wmCue_ID','ColorStim_ID','ProbeStim_ID'};
cols.classic = {'ColorStim_ID'};
eptypes.wm = {'Cue','Color','Probe'};
eptypes.cogload = {'Cue','Color','Probe'};
eptypes.classic = {'Color'};

% Extract those epochs!
ind=1;
for tid = 2:size(data_behav,1)
    % getting task information - so that we know what column headers to
    % pull, in addition to what name (type) to give the epoch
    switch data_behav{tid,strcmpi(data_behav(1,:),'Task')}
        case 1
            task = 'wm';
        case 2
            task = 'cogload';
        case 3 
            task = 'classic';
    end
    
    % extracting the necessary epochs for wm and cogload conditions, there are three epochs per trial 
    %(cue, color, probe). for classic, there is only one epoch per trial. this is also not condisidering 
    %any other flags inside the  set, like the response codes, etc.
    for cid = 1:length(cols.(task))
        if length(num2str(data_behav{tid,strcmpi(data_behav(1,:),cols.(task){cid})})) == 2 % because brain vision is stupid when it comes to reading port code, we have to fix this shit.
            epoch_info = [epoch_info;...
                         [{task},{sprintf('S %d',data_behav{tid,strcmpi(data_behav(1,:),cols.(task){cid})})},eptypes.(task)(cid),{ind},{tid-1}]];
        else
            epoch_info = [epoch_info;...
                         [{task},{sprintf('S%d',data_behav{tid,strcmpi(data_behav(1,:),cols.(task){cid})})},eptypes.(task)(cid),{ind},{tid-1}]];

        end
        ind=ind+1;
    end
end

%% grabbing RTs
epoch_info = [epoch_info,['RT';cell(size(epoch_info,1)-1,1)]];
trials = unique(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum'))));
for ti = 1:length(trials)
    temp = data_behav(find(cell2mat(data_behav(2:end,strcmpi(data_behav(1,:),'Trial')))==trials(ti))+1,:);
    task = temp{1,strcmpi(data_behav(1,:),'Task')};
     
    % rt for color discrimination 
    epoch_info(find(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum')))==trials(ti) & ...
                    strcmpi(epoch_info(2:end,strcmpi(epoch_info(1,:),'EpochType')),'Color'))+1,strcmpi(epoch_info(1,:),'RT')) = temp(1,strcmpi(data_behav(1,:),'Color_RT'));
    
    % rt for probe, rt for cue is NaN
    if task < 3
        epoch_info(find(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum')))==trials(ti) & ...
                        strcmpi(epoch_info(2:end,strcmpi(epoch_info(1,:),'EpochType')),'Probe'))+1,strcmpi(epoch_info(1,:),'RT')) = temp(1,strcmpi(data_behav(1,:),'Probe_RT'));
        epoch_info(find(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum')))==trials(ti) & ...
                        strcmpi(epoch_info(2:end,strcmpi(epoch_info(1,:),'EpochType')),'Cue'))+1,strcmpi(epoch_info(1,:),'RT')) = temp(1,strcmpi(data_behav(1,:),'Color_RT')); % this allows 
                    % the reaction time of 
    end   
end

%% identify which probe epoch follows a congruent & correct stroop event, as well as following incongruent & correct stroop event

% 1 = following congruent stroop correct response for stroop
% 2 = following incongruent stroop correct response for stroop
% 3 = following congruent stroop & incorrect response
% 4 = following incongruent stroop & incorrect response 
% both 1 and 2 follow CORRECT responses for stroop only
epoch_info = [epoch_info,['ProbeIdentity';num2cell(zeros(size(epoch_info,1)-1,1))]];
trials = unique(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum'))));

for ti = 1:length(trials)
    trial = trials(ti);
    ind = find(cell2mat(data_behav(2:end,strcmpi(data_behav(1,:),'Trial')))==trial)+1; %2 to 721
    stroop_acc = data_behav{ind,strcmpi(data_behav(1,:),'Color_Acc')}; % 1 = accurate, 0 = inaccurate 
    stroop_con = 2-data_behav{ind,strcmpi(data_behav(1,:),'ColorCongruency')}; % 1 = congruent, 0 = incongruent
    
    ind2 = find(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum')))==trial & ...
                strcmpi(epoch_info(2:end,strcmpi(epoch_info(1,:),'EpochType')),'Cue'))+1;
    ind3 = find(cell2mat(epoch_info(2:end,strcmpi(epoch_info(1,:),'TrialNum')))==trial & ...
                strcmpi(epoch_info(2:end,strcmpi(epoch_info(1,:),'EpochType')),'Probe'))+1;

    if stroop_acc == 1
        epoch_info([ind2,ind3],strcmpi(epoch_info(1,:),'ProbeIdentity')) = {2-(stroop_con==1)};
    else
        epoch_info([ind2,ind3],strcmpi(epoch_info(1,:),'ProbeIdentity')) = {4-(stroop_con==1)};
    end
end

                