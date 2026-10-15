```
function [newDescs, updatedDescs, deletedDescs, cancelled] = syncAvailableItems(obj, confirmDiscardFcn)
    ffItemRemoteVersions = obj.AnalysisFile.getFFItemRemoteVersionNumbers();
    currentFFItemVersions = table(obj.AvailableItemUUIDs, vertcat(obj.AvailableItems.VersionStr), 'VariableNames', {'FFItemId', 'Version'});

    newDescs = strings(0,1);
    updatedDescs = strings(0,1);
    deletedDescs = strings(0,1);
    cancelled = false;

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
            oldItems = tmpAvailableItems(isUpdate);
            updatedDescs = describeChanges(oldItems, updatedFFItems(updateIndex(isUpdate)));

            % Updating discards any unsaved local changes, so check with the user first.
            hasLocalChanges = [oldItems.HasUnsavedChanges]; % <-- swap for the real property
            if(any(hasLocalChanges))
                if(~confirmDiscardFcn(updatedDescs(hasLocalChanges)))
                    cancelled = true;
                    updatedDescs = strings(0,1);
                    return
                end
            end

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

```

```
function changes = getRemoteUpdates(obj, confirmDiscardFcn)
    arguments
        obj
        confirmDiscardFcn (1,1) function_handle = @(~) true
    end

    changes = struct("NewItems", strings(0,1), "UpdatedItems", strings(0,1), ...
        "DeletedItems", strings(0,1), "UpdatedFigureLists", strings(0,1), "Cancelled", false);

    [changes.NewItems, changes.UpdatedItems, changes.DeletedItems, changes.Cancelled] = ...
        obj.syncAvailableItems(confirmDiscardFcn);

    % Figure lists depend on the items, so don't touch them if the user backed out.
    if(~changes.Cancelled)
        changes.UpdatedFigureLists = obj.syncAvailableFigureLists();
    end
end
```

```
function refresh(obj)
    changes = obj.FFModel.getRemoteUpdates(@obj.confirmDiscardLocalChanges);
    if(~changes.Cancelled)
        obj.showRemoteUpdates(changes);
    end
end
```

```
%% Member confirmDiscardLocalChanges (Private)
% Description: Asks the user whether to discard unsaved local changes that a
% remote update would overwrite.
%
% Inputs:
%   descs: string array describing the affected items
%
% Returns:
%   proceed: true if the user chose to proceed
%
function proceed = confirmDiscardLocalChanges(~, descs)
    MAX_SHOWN = 15;
    lines = ["The following items have unsaved local changes that will be discarded by the remote update:"; ""; ...
        "    " + descs(1:min(end, MAX_SHOWN))];
    if(numel(descs) > MAX_SHOWN)
        lines(end+1,1) = "    ... and " + (numel(descs) - MAX_SHOWN) + " more";
    end

    choice = questdlg(cellstr(lines), "Discard local changes?", "Proceed", "Cancel", ...
        struct("Default", "Cancel", "Interpreter", "none"));
    proceed = strcmp(choice, "Proceed");
end
```