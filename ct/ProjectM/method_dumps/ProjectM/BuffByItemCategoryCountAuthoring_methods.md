Type: BuffByItemCategoryCountAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffByItemCategoryCountAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buff = this.Buff
		ulong local5 = 0
		System.Int64 itemCategory = this.ItemCategory

		System.Int32 guidHash = buff.GuidHash

		System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.BuffByItemCategoryCount>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BuffByItemCategoryCount> dynamicBuffer = .AddBuffer<ProjectM.BuffByItemCategoryCount>()

		    System.Int32 int32 = .Add()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffByItemCategoryCountAuthoring
	System.Void .ctor()

		base..ctor()
		return


