Type: LifeLeechSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.LifeLeechSettings
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.LifeLeechSettings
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

		Unity.Entities.DynamicBuffer`1<ProjectM.LifeLeechSetting> dynamicBuffer = .AddBuffer<ProjectM.LifeLeechSetting>()
		ProjectM.LifeLeechSettings/LifeLeechSettingsArray settings = this.Settings

		System.Collections.Generic.IEnumerator`1<ProjectM.LifeLeechSetting> enumerator = settings.GetEnumerator()

		if (local4 < local18)
		    local4 += local4
		    local4 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_1849E3F06
        endif

		if (local4 >= local20)
            goto INSN_1849E3E87
        endif
		local4 += local4

		if (local4 == local20)
            goto INSN_1849E3EEF
        endif
		local4 += 1

		INSN_1849E3E87:
		  = local4.
		  = local4.

		System.Int32 int32 = .Add()
		endwhile
    
		goto INSN_1849E4001
    
		 += constant35
		int32 += 312
		int32 += constant31

		INSN_1849E3EEF:
		 += constant35
		int32 += 312
		int32 += constant31

		INSN_1849E3F06:
		ulong local24 = 0

		if (enumerator == 0)
        goto INSN_1849E3F4B
    endif

		INSN_1849E3F4B:

		if (local23 != 0)
        goto INSN_1849E4007
    endif

		System.String name = .name

		System.String string = System.String.Concat("(LifeLeechSettings) ", name) //(String str0, String str1)

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString("(LifeLeechSettings) ") //(String assetGuid)
		System.Int32 local32 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()

		INSN_1849E4001:
		throw new System.NullReferenceException()

		INSN_1849E4007:



	Generated Pseudocode:

	Declaring Type: ProjectM.LifeLeechSettings
	System.Void .ctor()

		base..ctor()
		return


