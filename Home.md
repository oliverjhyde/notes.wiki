function [newDescs, updatedDescs, deletedDescs] = syncAvailableItems(obj)
    ffItemRemoteVersions = obj.AnalysisFile.getFFItemRemoteVersionNumbers();
    currentFFItemVersions = table(obj.AvailableItemUUIDs, vertcat(obj.AvailableItems.VersionStr), 'VariableNames', {'FFItemId', 'Version'});

    newDescs = strings(0,1);
    updatedDescs = strings(0,1);
    deletedDescs = strings(0,1);

    tmpAvailableItems = obj.AvailableItems;
    isUpdated = false;

    % Load any new ones
    if(~isempty(currentFFItemVersions) && ~isempty(ffItemRemoteVersions))
        [~, remoteChangesIdx] = setdiff(ffItemRemoteVersions, currentFFItemVersions, 'rows');

        if(any(remoteChangesIdx))
            isUpdated = true;
            newFFItemIds = ffItemRemoteVersions.FFItemId(remoteChangesIdx);
            updatedFFItems = obj.AnalysisFile.getLatestFFItems("FFItemId", newFFItemIds)';

            [isUpdate, updateIndex] = ismember(currentFFItemVersions.FFItemId, newFFItemIds);

            % Describe the changes while the old items are still available
            updatedDescs = describeChanges(tmpAvailableItems(isUpdate), updatedFFItems(updateIndex(isUpdate)));

            tmpAvailableItems(isUpdate) = deal(updatedFFItems(updateIndex(isUpdate)));

            isNew = ~ismember(newFFItemIds, currentFFItemVersions.FFItemId);
            newDescs = describeItems(updatedFFItems(isNew));
            tmpAvailableItems = [tmpAvailableItems; updatedFFItems(isNew)];
        end

    elseif(~isempty(ffItemRemoteVersions))
        isUpdated = true;
        tmpAvailableItems = obj.AnalysisFile.getLatestFFItems();
        newDescs = describeItems(tmpAvailableItems);
    end

    % Remove any deleted ones
    if(~isempty(currentFFItemVersions))
        % Ignore any local ones at version 0.00.
        databasedFFItemIds = vertcat(tmpAvailableItems([tmpAvailableItems.IsDatabased]).FFItemId);

        if(isempty(ffItemRemoteVersions))
            isUpdated = true;
            deletedDescs = describeItems(tmpAvailableItems([tmpAvailableItems.IsDatabased]));
            tmpAvailableItems = tmpAvailableItems(~[tmpAvailableItems.IsDatabased]);
        else
            deletedIdx = ~ismember(databasedFFItemIds, ffItemRemoteVersions.FFItemId);
            if(any(deletedIdx))
                isUpdated = true;
                deletedItemsIdx = ismember([tmpAvailableItems.FFItemId], databasedFFItemIds(deletedIdx));
                deletedDescs = describeItems(tmpAvailableItems(deletedItemsIdx));
                tmpAvailableItems(deletedItemsIdx) = [];
            end
        end
    end

    % Update the items.
    if(isUpdated)
        obj.setAvailableItems(tmpAvailableItems);
    end

    function out = describeItems(items) %helper func
        out = strings(numel(items), 1);
        for k = 1:numel(items)
            out(k) = string(items(k).Title) + " (" + string(items(k).VersionStr) + ")";
        end
    end

    function out = describeChanges(oldItems, newItems) %helper func
        out = strings(numel(oldItems), 1);
        for k = 1:numel(oldItems)
            oldTitle = string(oldItems(k).Title);
            newTitle = string(newItems(k).Title);
            oldVer = string(oldItems(k).VersionStr);
            newVer = string(newItems(k).VersionStr);
            if(oldTitle == newTitle)
                out(k) = newTitle + " (" + oldVer + " -> " + newVer + ")";
            else
                out(k) = oldTitle + " (" + oldVer + ") -> " + newTitle + " (" + newVer + ")";
            end
        end
    end
end


function updatedDescs = syncAvailableFigureLists(obj)
    figureListRemoteVersions = obj.AnalysisFile.getFigureListRemoteVersionNumbers();
    currentFigureListVersions = table(vertcat(obj.AvailableFigureLists.FigureListId), vertcat(obj.AvailableFigureLists.Version), 'VariableNames', {'FigureListId', 'Version'});

    updatedDescs = strings(0,1);
    isUpdated = false;
    tmpFigLists = obj.AvailableFigureLists;

    if(~isempty(currentFigureListVersions) && ~isempty(figureListRemoteVersions))
        [~, remoteChangesIdx] = setdiff(figureListRemoteVersions, currentFigureListVersions, 'rows');

        if(any(remoteChangesIdx))
            isUpdated = true;
            updatedFigListIds = figureListRemoteVersions.FigureListId(remoteChangesIdx);
            updatedFigLists = obj.AnalysisFile.getLatestFigureLists("FigureListId", updatedFigListIds);

            [isUpdate, updateIndex] = ismember(currentFigureListVersions.FigureListId, updatedFigListIds);

            % Describe the changes while the old lists are still available
            oldLists = tmpFigLists(isUpdate);
            newLists = updatedFigLists(updateIndex(isUpdate));
            updatedDescs = strings(numel(oldLists), 1);
            for k = 1:numel(oldLists)
                updatedDescs(k) = string(oldLists(k).FigureListId) + " (" + string(oldLists(k).Version) + " -> " + string(newLists(k).Version) + ")";
            end

            tmpFigLists(isUpdate) = deal(updatedFigLists(updateIndex(isUpdate)));
        end

        % Update the lists.
        if(isUpdated)
            obj.setAvailableFigureLists(tmpFigLists);

            % Force an update on the FigureListController (see your existing comment)
            obj.notify('FigureListChanged', Freeform.EventData.FigureListEventData(updatedFigListIds));
        end
    end
end



%% Member showRemoteUpdates (Private)
% Description: Popup listing what changed in the remote FAF on refresh.
%
% Inputs:
%   changes: struct of string arrays returned by FFModel.getRemoteUpdates
%
function showRemoteUpdates(~, changes)
    lines = [
        formatSection("New items", changes.NewItems)
        formatSection("Updated items", changes.UpdatedItems)
        formatSection("Deleted items", changes.DeletedItems)
        formatSection("Updated figure lists", changes.UpdatedFigureLists)];

    if(isempty(lines))
        lines = "No remote changes found.";
    end

    msgbox(lines, "Refresh", "help", struct("WindowStyle", "modal", "Interpreter", "none"));

    function out = formatSection(heading, labels) %helper func
        MAX_SHOWN = 15;
        out = strings(0,1);
        if(isempty(labels))
            return
        end
        out = [heading + " (" + numel(labels) + "):"; "    " + labels(1:min(end, MAX_SHOWN))];
        if(numel(labels) > MAX_SHOWN)
            out(end+1,1) = "    ... and " + (numel(labels) - MAX_SHOWN) + " more";
        end
        out(end+1,1) = "";
    end
end
