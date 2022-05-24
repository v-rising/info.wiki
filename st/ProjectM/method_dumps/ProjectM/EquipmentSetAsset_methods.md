Type: EquipmentSetAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSetAsset
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSetAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local10 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local12 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local12) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.EquipmentSetElements> dynamicBuffer = .AddBuffer<ProjectM.EquipmentSetElements>()
		ProjectM.EquipmentSetAsset/EquipmentSetBuffs settings = this.Settings

		System.Collections.Generic.IEnumerator`1<ProjectM.EquipmentSetElements_Editor> enumerator = settings.GetEnumerator()

		if (enumerator == 0)
            goto INSN_184A3F682
        endif

		if (local4 < local19)
		    local4 += local4

		    if (local4 == local19)
                goto INSN_184A3F66B
            endif
		    local4 += 1
		endif
        
		  = local4.

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(local4) //(T elem)
		endwhile
    
		goto INSN_184A3F8D5
    
		local4 += local4
		int32 += 312
		int32 += constant35

		INSN_184A3F682:
		local4 += 1

		if (enumerator == 0)
        goto INSN_184A3F6D8
    endif

		INSN_184A3F6D8:

		if (local4 != 0)
        goto INSN_184A3F8DB
    endif

		if (local4 == 0)
        goto INSN_184A3F6F6
    endif
		System.Int32 -1 = 4294967295

		INSN_184A3F6F6:

		Unity.Entities.DynamicBuffer`1<ProjectM.EquipmentSet> dynamicBuffer2 = .AddBuffer<ProjectM.EquipmentSet>()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
        goto INSN_184A3F7E9
    endif

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString()

		System.Int32 index = local3.Index

		System.Int32 int322 = .Add()

		INSN_184A3F7E9:
		ulong local38 = 0

		.Dispose()

		if (local4 != 0)
        goto INSN_184A3F8EC
    endif

		System.String name = .name

		System.String string = System.String.Concat("(EquipmentSetAsset) ", name) //(String str0, String str1)

		ProjectM.PrefabGUID prefabGUID3 = ProjectM.PrefabGUID.FromGuidString("(EquipmentSetAsset) ") //(String assetGuid)
		System.Int32 local45 = prefabGUID3.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184A3F8D5:
		throw new System.NullReferenceException()

		INSN_184A3F8DB:
		throw new System.NullReferenceException()

		INSN_184A3F8EC:



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSetAsset
	System.Void .ctor()

		base..ctor()
		return


