Type: Unit_StatsSettings_Asset


	Generated Pseudocode:

	Declaring Type: ProjectM.Unit_StatsSettings_Asset
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.Unit_StatsSettings_Asset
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

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitStatsSettingsElement> dynamicBuffer = .AddBuffer<ProjectM.UnitStatsSettingsElement>()
		System.Collections.Generic.List`1<ProjectM.Unit_StatsSettings_EditorData> statsEditorData = this.statsEditorData

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 != False)
		      = local3.
		      = local3.

		    [instruction error - managed method being called is null]
		      = local3.
		      = local3.

		    System.Int32 int32 = .Add()
		endif
        
		ulong local24 = 0

		.Dispose()

		if (local23 != 0)
            goto INSN_180FE5133
        endif

		System.String name = .name

		System.String string = System.String.Concat("(UnitStatsSetting) ", name) //(String str0, String str1)

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString("(UnitStatsSetting) ") //(String assetGuid)
		System.Int32 local31 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180FE5133:



	Generated Pseudocode:

	Declaring Type: ProjectM.Unit_StatsSettings_Asset
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Unit_StatsSettings_EditorData> list = new System.Collections.Generic.List`1<ProjectM.Unit_StatsSettings_EditorData>()

		list..ctor()
		this.statsEditorData = list

		base..ctor()
		return


