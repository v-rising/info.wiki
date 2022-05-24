Type: ItemDataDropGroupComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.ItemDataDropGroup>()

		Unity.Entities.DynamicBuffer`1<ProjectM.ItemDataDropGroupBuffer> dynamicBuffer = .AddBuffer<ProjectM.ItemDataDropGroupBuffer>()
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupComponent/ItemDataDropItemEntry> items = this.Items

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)
		      = local4.

		    [instruction error - managed method being called is null]
		      = local4.
		      = local4.

		    System.Int32 int32 = .Add()
		endif
        
		local5 += 1

		.Dispose()

		if (constant43 != 0)
            goto INSN_18296B7FC
        endif

		if (local5 == 0)
            goto INSN_18296B52B
        endif
		System.Int32 -1 = 4294967295

		INSN_18296B52B:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_18296B60D
        endif
		  = local4.

		[instruction error - managed method being called is null]
		  = local4.
		  = local4.

		System.Int32 int322 = .Add()

		INSN_18296B60D:
		local20 += 1

		.Dispose()

		if (local25 != 0)
            goto INSN_18296B812
        endif

		if (local20 == 0)
            goto INSN_18296B67E
        endif
		System.Int32 local30 = local20 - 1

		INSN_18296B67E:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_18296B751
        endif
		  = local4.

		[instruction error - managed method being called is null]
		  = local4.

		System.Int32 int323 = .Add()

		INSN_18296B751:
		int323 = local30

		.Dispose()

		if (local25 != 0)
            goto INSN_18296B828
        endif

		System.Int32 guidHash2 = component.GuidHash

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.ItemDataDropGroup>()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18296B7FC:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18296B812:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18296B828:



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupComponent
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupComponent
	System.Void .ctor()

		base..ctor()
		return


