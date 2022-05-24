Type: UnitUptimeSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSettings
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSettings
	ProjectM.UnitUptimeSetting Convert()

		ProjectM.DayTimeSpan dayTimeSpan = .Convert()
		System.Byte endHour = dayTimeSpan.EndHour

		ProjectM.DayTimeSpanBlob dayNightSpanBlob = ProjectM.DayTimeSpan.GetDayNightSpanBlob()
		this. = local2
		this.m_CachedPtr = 0
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSettings
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local8 = prefabGUID.GuidHash

		System.Boolean boolean = _Guid.AddComponentData<ProjectM.PrefabGUID>()
		ulong local10 = 0

		System.Boolean boolean2 = _Guid.AddComponentData<Unity.Entities.Prefab>(entity, local10) //(Entity entity, T componentData)
		ProjectM.DayTimeSpanSettings allowedSpawnTimes = this.AllowedSpawnTimes
		ulong local17 = 0

		ProjectM.DayTimeSpan dayTimeSpan = _Guid.Convert()
		System.Byte endHour = dayTimeSpan.EndHour

		ProjectM.DayTimeSpanBlob dayNightSpanBlob = ProjectM.DayTimeSpan.GetDayNightSpanBlob()

		System.Boolean boolean3 = endHour.AddComponentData<ProjectM.UnitUptimeSetting>(entity, local17) //(Entity entity, T componentData)

		System.String name = base.name

		System.String string = System.String.Concat("(UnitUptime) ", name) //(String str0, String str1)
		System.String _Guid2 = this._Guid

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString(_Guid2) //(String assetGuid)
		System.Int32 local32 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString(_Guid2) //(String hexString)

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSettings
	System.Void .ctor()
		this.ActiveHoursDuration = 1
		this.ActivePercentage = 0.1

		base..ctor()
		return


