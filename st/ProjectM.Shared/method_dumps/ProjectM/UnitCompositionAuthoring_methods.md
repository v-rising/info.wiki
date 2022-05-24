Type: UnitCompositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionAuthoring
	ProjectM.UnitCompositionId Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, ProjectM.DayTimeSpanSettings timeRequirementOverride)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.UnitCompositionGroupEntry>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> dynamicBuffer = .AddBuffer<ProjectM.UnitCompositionGroupEntry>(entity) //(Entity entity)
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.UnitCompositionGroupUnitEntry>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_180FE2B8E
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> dynamicBuffer2 = .AddBuffer<ProjectM.UnitCompositionGroupUnitEntry>(entity) //(Entity entity)

		INSN_180FE2B8E:

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> buffer = .GetBuffer<ProjectM.UnitCompositionGroupEntry>(entity) //(Entity entity)

		System.Int32 length = .Length

		ProjectM.UnitCompositionGroup[] componentsInChildren = base.GetComponentsInChildren<ProjectM.UnitCompositionGroup>()
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 length2 = componentsInChildren.Length

		if (local12 >= length2)
            goto INSN_180FE2E1C
        endif
		ProjectM.UnitCompositionGroup unitCompositionGroup = componentsInChildren[local13]
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> unitPrefabs = unitCompositionGroup.UnitPrefabs
		ulong local18 = 0
		ulong local21 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(timeRequirementOverride, local21) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_180FE2CA6
        endif
		ProjectM.DayTimeSpanSettings timeRequirement = unitCompositionGroup.TimeRequirement
		ulong local25 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(timeRequirement, local25) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_180FE2CBB
        endif
		ProjectM.DayTimeSpanSettings timeRequirement2 = unitCompositionGroup.TimeRequirement

		INSN_180FE2CA6:
		ulong local28 = 0

		ProjectM.PrefabGUID prefabGuid = timeRequirementOverride.PrefabGuid
		System.Int32 local30 = prefabGuid.GuidHash

		INSN_180FE2CBB:

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> buffer2 = timeRequirementOverride.GetBuffer<ProjectM.UnitCompositionGroupUnitEntry>(local28) //(Entity entity)

		System.Int32 length3 = timeRequirementOverride.Length
		ulong local33 = 0
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> unitPrefabs2 = unitCompositionGroup.UnitPrefabs

		if (local33 >= )
            goto INSN_180FE2DCD
        endif

		ProjectM.PrefabGuidComponent assetInEditor = length3.GetAssetInEditor()

		System.Int32 count = assetInEditor.Count

		System.Boolean boolean5 = assetInEditor.TryGetComponent<ProjectM.VBloodUnitTagComponent>(local4) //(T& component)

		if (boolean5 != False)
            goto INSN_180FE2D78
        endif
		ulong local39 = 0

		[instruction error - managed method being called is null]

		INSN_180FE2D78:
		  = local4.
		  = local39.
		ulong local41 = 0

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(local39) //(String assetGuid)

		System.Int32 int32 = local39.Add(local41) //(T elem)
		local33 += 1

		INSN_180FE2DCD:

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> dynamicBuffer3 = local39.AddBuffer<ProjectM.UnitCompositionGroupEntry>(local41) //(Entity entity)

		System.Int32 int322 = local39.Add(local41) //(T elem)
		local13 += 1

		INSN_180FE2E1C:
		int322 = length
		return int322
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionAuthoring
	System.Int32 GetMaxPossibleUnits()
		ulong local1 = 0

		ProjectM.UnitCompositionGroup[] componentsInChildren = base.GetComponentsInChildren<ProjectM.UnitCompositionGroup>()
		System.Int32 length = componentsInChildren.Length

		while (local1 < length)
		    ProjectM.UnitCompositionGroup unitCompositionGroup = componentsInChildren[local1]
		    System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> unitPrefabs = unitCompositionGroup.UnitPrefabs
		    System.Int32 _size = unitPrefabs._size

		    if (_size > local1)
		    endif
            
		    local1 += 1
		endwhile
        
		return local1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionAuthoring
	System.Void .ctor()

		base..ctor()
		return


