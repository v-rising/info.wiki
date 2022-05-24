Type: DropFromTablesOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DropFromTablesOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		base.ConvertEventIds()
		ProjectM.DropAtLocation dropAt = this.DropAt
		ProjectM.DropTriggerType dropTrigger = this.DropTrigger
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert()

		System.Boolean boolean = .HasComponent<ProjectM.DropFromTablesOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropFromTablesOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.DropFromTablesOnGameplayEvent>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropFromTablesOnGameplayEvent> buffer = .GetBuffer<ProjectM.DropFromTablesOnGameplayEvent>()
		endif
        

		System.Int32 int322 = .Add(local4) //(T elem)
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets = this.DropTableAssets

		if (dropTableAssets == 0)
            goto INSN_1849D6486
        endif

		if ( <= local5)
            goto INSN_1849D6486
        endif

		System.Boolean boolean2 = .HasComponent<ProjectM.DropTableBuffer>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_1849D6368
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.DropTableBuffer>()

		INSN_1849D6368:

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer2 = .GetBuffer<ProjectM.DropTableBuffer>()
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets2 = this.DropTableAssets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1849D6458
        endif
		ulong local27 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(local4, local27) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1849D63B3
        endif

		[instruction error - managed method being called is null]
		ProjectM.DropTriggerType dropTrigger2 = this.DropTrigger

		System.Int32 int323 = .Add(local4) //(T elem)

		INSN_1849D6458:

		.Dispose()

		if (local32 != 0)
            goto INSN_1849D64A1
        endif

		INSN_1849D6486:
		return
		throw new System.NullReferenceException()

		INSN_1849D64A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropFromTablesOnGameplayEventAuthoring
	System.Void FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets = this.DropTableAssets
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = dropTableAssets._items
		     local6 = _items[]

		    [instruction error - managed method being called is null]
		    System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets2 = this.DropTableAssets
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = dropTableAssets2._items
		     local11 = _items2[]

		    ProjectM.DropTableDataAsset dropTableDataAsset = summary.AdjustForRemapping<ProjectM.DropTableDataAsset>()
		    System.Int64 local13 = 1

		    summary.ProcessChild(dropTableDataAsset, local13, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)
		    System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets3 = this.DropTableAssets
		    local3 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropFromTablesOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


