Type: DropTableDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem> GetAllDropItems(System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> checkedShared)
		ulong local3 = 0

		if (checkedShared == 0)
		    System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> list = new System.Collections.Generic.List`1<ProjectM.DropTableDataAsset>()

		    list..ctor()
		endif
        
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem> list2 = new System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem>()

		list2..ctor()
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem> dropItems = this.DropItems

		list2.AddRange(dropItems) //(IEnumerable`1 collection)
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> sharedDropTables = this.SharedDropTables

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1824F36AD
        endif

		System.Boolean boolean2 = checkedShared.Contains(local3) //(T item)

		if (boolean2 != False)
            goto INSN_1824F3632
        endif

		checkedShared.Add(local3) //(T item)

		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem> allDropItems = local3.GetAllDropItems(checkedShared) //(List`1 checkedShared)

		list2.AddRange(allDropItems) //(IEnumerable`1 collection)

		INSN_1824F36AD:

		.Dispose()

		if (local15 != 0)
            goto INSN_1824F370E
        endif
		return list2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1824F370E:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup> GetAllDropGroups(System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> checkedShared)
		ulong local3 = 0

		if (checkedShared == 0)
		    System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> list = new System.Collections.Generic.List`1<ProjectM.DropTableDataAsset>()

		    list..ctor()
		endif
        
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup> list2 = new System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup>()

		list2..ctor()
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup> dropGroups = this.DropGroups

		list2.AddRange(dropGroups) //(IEnumerable`1 collection)
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> sharedDropTables = this.SharedDropTables

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1824F345D
        endif

		System.Boolean boolean2 = checkedShared.Contains(local3) //(T item)

		if (boolean2 != False)
            goto INSN_1824F33E2
        endif

		checkedShared.Add(local3) //(T item)

		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup> allDropGroups = local3.GetAllDropGroups(checkedShared) //(List`1 checkedShared)

		list2.AddRange(allDropGroups) //(IEnumerable`1 collection)

		INSN_1824F345D:

		.Dispose()

		if (local15 != 0)
            goto INSN_1824F34BE
        endif
		return list2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1824F34BE:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		throw new System.NullReferenceException()

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.Exception exception = new System.Exception()

		exception..ctor("We don't support traditional conversion outside of editor no longer.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Void OnValidate()
		. = 18446744073709551614
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem> dropItems = this.DropItems

		if (dropItems != 0)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		    ulong local5 = 0

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        if (boolean == False)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (boolean != False)
                    goto INSN_1824F3822
                endif

		        if (local5 <= 0x3F800000)
                    goto INSN_1824F3826
                endif

		        INSN_1824F3822:

		        INSN_1824F3826:
		    endif
            

		    .Dispose()

		    if (local9 != 0)
                goto INSN_1824F3890
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1824F3890:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableDataAsset
	System.Void .ctor()

		base..ctor()
		return


