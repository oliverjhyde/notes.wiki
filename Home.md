```
%% Member createTonalConditions
% Description: extracts tonals from obj.Spectra and generates tonal conditions
% Returns: conditions - array of Current/Reference/Vessel/Class Data.TonalCondition
%
function conditions = createTonalConditions(obj)

    allTonals = Data.Tonal.empty;
    allSpectra = obj.Spectra.filter(obj.BaseFilter{:}, obj.Filter.FilterArgs{:});
    % Do DbSpectra in one lump first as this does not have a cache to clear.
    dbSpectraIdx = [allSpectra.IsDatabasedSpectra];
    dbSpectra = allSpectra(dbSpectraIdx);
    rangingSpectra = allSpectra(~dbSpectraIdx);
    allTonals = [allTonals; dbSpectra.getAllTonals()];

    if isempty(allTonals) && isempty(rangingSpectra)
        conditions = Data.TonalCondition.empty;
        return
    end

    newTonals = loadTonalsFromRangingSpectra();
    allTonals = vertcat(allTonals,newTonals{:});

    % Group the tonals into current, reference and other
    allTonals = allTonals.filter("IsTonalAssigned", true, "ExcludedTonal", false, "Valid", true);

    % Invalidate the conditions cache only if the underlying data has
    % changed. This is deliberately taken before any filtering on the
    % current/reference ranging so that switching ranging keeps the cache.
    tonalKey = sort(vertcat(allTonals.TonalUUID));
    if ~isequal(tonalKey, obj.ConditionsCacheKey)
        obj.ConditionsCache = remove(obj.ConditionsCache, keys(obj.ConditionsCache));
        obj.ConditionsCacheKey = tonalKey;
    end

    currentTonals = allTonals.filter("RangingID", obj.InteractionData.CurrentRangingID);

    % Ensure we only include tonals with the same aspect
    % hashes as the current ranging.
    aspectHashes = currentTonals.getUnique("HashAspect");
    allTonals = allTonals.filter("HashAspect", aspectHashes);

    referenceTonals = allTonals.filter("RangingID", obj.InteractionData.ReferenceRangingID);

    % Create current and reference conditions - these are based from tonals in a single ranging
    currentConditions = Data.TonalCondition.createTonalCondition(currentTonals,"ConditionType","Current");
    referenceConditions = Data.TonalCondition.createTonalCondition(referenceTonals,"ConditionType","Reference");

    % Collect the current and reference conditions
    conditions = [Data.TonalCondition.empty(0,1); currentConditions; referenceConditions];

    % Create the other ranging conditions: reference conditions + conditions created from other tonals grouped by rangingID.
    classID = unique([currentConditions.VesselClassUUID]);
    vesselID = unique([currentConditions.VesselID]);
    createClassConds = ~isempty(classID) && ~isKey(obj.ConditionsCache, classID);
    createVesselConds = ~isempty(vesselID) && ~isKey(obj.ConditionsCache, vesselID);

    createOtherConditionsIfRequired();

    if ~isempty(classID) && isKey(obj.ConditionsCache, classID)
        conditions = [conditions; obj.ConditionsCache{classID}];
    end
    if ~isempty(vesselID) && isKey(obj.ConditionsCache, vesselID)
        conditions = [conditions; obj.ConditionsCache{vesselID}];
    end

    %%
    function newTonals = loadTonalsFromRangingSpectra()
        % Identify the root SpectraUUID to avoid clearing cache &
        % reloading for the same root
        rangingSpectraRootUUID = strings(size(rangingSpectra));
        for ii = 1:numel(rangingSpectra)
            rangingSpectraRootUUID(ii) = rangingSpectra(ii).root().SpectraUUID;
        end

        [~,ia,ic] = unique(rangingSpectraRootUUID,"stable");
        newTonals = cell(numel(ia),1);
        for ii = 1:numel(ia)
            rangingSpectraWithSharedRoot = rangingSpectra(ii==ic);
            newTonals{ii} = vertcat(rangingSpectraWithSharedRoot.getAllTonals());
            % Need to clear the cache of the root to avoid clogging up
            % all the memory (particularly when VTF files are present).
            rangingSpectraWithSharedRoot(1).root().clearCache();
        end
    end

    %%
    function createOtherConditionsIfRequired
        if createClassConds || createVesselConds
            curRefTonals = [currentTonals; referenceTonals];
            if ~isempty(curRefTonals)
                allUUIDs = vertcat(allTonals.TonalUUID);
                [~,ia] = setdiff(allUUIDs, vertcat(curRefTonals.TonalUUID),"stable"); % 86% faster to do on UUIDs instead of objects
                otherTonals = allTonals(ia);
                otherConditions = [referenceConditions; Data.TonalCondition.createTonalCondition(otherTonals, "Vars", "RangingID")];
            else
                otherConditions = referenceConditions;
            end
            if createClassConds && ~isempty(otherConditions)
                % Create class conditions from already calculated other ranging conditions (filter on VesselClassUUID)
                % Using indexing rather than .filter to avoid .get()
                classConditions = otherConditions([otherConditions.VesselClassUUID] == classID);
                classConditions = Data.TonalCondition.createTonalCondition(classConditions, "ConditionType", "Class");
                obj.ConditionsCache(classID) = {classConditions};
            end

            if createVesselConds && ~isempty(otherConditions)
                % Create vessel conditions from already calculated other conditions
                % Note that filtering is deliberately done on VesselID NOT
                % VesselUUID as that would then be a specific vessel variant
                % whereas for NB sources the variant is defined by the
                % SourceVariant, not the VesselVariant.
                % Using VesselID ensures that this includes all tonals with
                % that same VesselID regardless of VesselVariant.
                % Using indexing rather than .filter to avoid .get()
                vesselConditions = otherConditions([otherConditions.VesselID] == vesselID);
                vesselConditions = Data.TonalCondition.createTonalCondition(vesselConditions, "ConditionType", "Vessel");
                obj.ConditionsCache(vesselID) = {vesselConditions};
            end
        end
    end
end
```