Type: DayTimeSpanSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpanSettings
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpanSettings
	ProjectM.DayTimeSpan Convert()
		this. = local5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpanSettings
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local8 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local10 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local10) //(Entity entity, T componentData)
		ProjectM.TimeSpanWeekDayFlag days = this.Days
		System.Int32 startMonth = this.StartMonth
		System.Int32 endMonth = this.EndMonth
		System.Int32 startHour = this.StartHour
		System.Int32 endHour = this.EndHour
		System.Int32 startMinute = this.StartMinute
		System.Int32 endMinute = this.EndMinute

		System.Boolean boolean3 = .AddComponentData<ProjectM.DayTimeSpan>()

		System.String name = base.name

		System.String string = System.String.Concat("(DayTimeSpan) ", name) //(String str0, String str1)
		System.String _Guid2 = this._Guid

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString(_Guid2) //(String assetGuid)
		System.Int32 local30 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpanSettings
	System.Void .ctor()
		this.Days = 1
		this.EndMonth = 11
		this.EndHour = 23
		this.EndMinute = 59

		base..ctor()
		return


