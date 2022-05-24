Type: VBloodItemSourceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodItemSourceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.BloodConsumeSourceComponent> vBloodUnit = this.VBloodUnit

		System.Boolean isReferenceSet = vBloodUnit.IsReferenceSet

		if (isReferenceSet != False)
		    ProjectM.WeakAssetReference`1<ProjectM.BloodConsumeSourceComponent> vBloodUnit2 = this.VBloodUnit

		    ProjectM.PrefabGUID prefabGUID = vBloodUnit2.GetPrefabGUID()
		    System.Int32 local10 = prefabGUID.GuidHash

		    System.Boolean boolean = .AddComponentData<ProjectM.VBloodItemSource>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodItemSourceComponent
	System.Void .ctor()

		base..ctor()
		return


