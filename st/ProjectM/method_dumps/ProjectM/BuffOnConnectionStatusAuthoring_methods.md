Type: BuffOnConnectionStatusAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .HasComponent<ProjectM.BuffOnConnectionStatusElement>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BuffOnConnectionStatusElement> dynamicBuffer = .AddBuffer<ProjectM.BuffOnConnectionStatusElement>()
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.BuffOnConnectionStatusElement> buffer = .GetBuffer<ProjectM.BuffOnConnectionStatusElement>()
		ProjectM.PrefabGuidComponent buffPrefab = this.BuffPrefab

		System.Int32 guidHash = buffPrefab.GuidHash
		System.Boolean onConnect = this.OnConnect

		System.Int32 int32 = .Add(guidHash) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffOnConnectionStatusAuthoring
	System.Void .ctor()

		base..ctor()
		return


