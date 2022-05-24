Type: BuffResistanceAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffResistanceAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local10 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()

		System.Boolean boolean2 = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.BuffResistanceElement> dynamicBuffer = .AddBuffer<ProjectM.BuffResistanceElement>()
		ProjectM.BuffResistanceAsset/BuffResistanceArray resistances = this.Resistances

		System.Collections.Generic.IEnumerator`1<ProjectM.BuffResistanceElement> enumerator = resistances.GetEnumerator()

		if (local4 < local17)
		    local4 += local4
		    local4 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_1827B3BF6
        endif

		if (local4 >= local19)
            goto INSN_1827B3B77
        endif
		local4 += local4

		if (local4 == local19)
            goto INSN_1827B3BDF
        endif
		local4 += 1

		INSN_1827B3B77:
		  = local4.
		  = local4.

		System.Int32 int32 = .Add()
		endwhile
    
		goto INSN_1827B3D4D
    
		 += constant35
		int32 += 312
		int32 += constant31

		INSN_1827B3BDF:
		 += constant35
		int32 += 312
		int32 += constant31

		INSN_1827B3BF6:
		ulong local23 = 0

		if (enumerator == 0)
        goto INSN_1827B3C7E
    endif

		if (local23 >= local24)
        goto INSN_1827B3C67
    endif
		local23 += local23
		local23 += 1

		INSN_1827B3C67:
		  = local23.

		INSN_1827B3C7E:
		ulong local26 = 0

		if (local22 != 0)
        goto INSN_1827B3D53
    endif
		local26 += local26
		local23 += 312
		local23 += constant41

		System.String name = .name

		System.String string = System.String.Concat("(BuffResistanceAsset) ", name) //(String str0, String str1)

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString("(BuffResistanceAsset) ") //(String assetGuid)
		System.Int32 local32 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()

		INSN_1827B3D4D:
		throw new System.NullReferenceException()

		INSN_1827B3D53:



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffResistanceAsset
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffResistanceAsset
	System.Void .ctor()

		base..ctor()
		return


