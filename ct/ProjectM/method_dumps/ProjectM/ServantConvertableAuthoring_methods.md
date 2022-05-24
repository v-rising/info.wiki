Type: ServantConvertableAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantConvertableAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> servantUnit = this.ServantUnit

		System.Boolean isReferenceSet = servantUnit.IsReferenceSet

		if (isReferenceSet != False)

		    ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()
		    ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> servantUnit2 = this.ServantUnit

		    ProjectM.PrefabGUID prefabGUID = servantUnit2.GetPrefabGUID()
		    System.Int32 local11 = prefabGUID.GuidHash

		    System.Boolean boolean = .AddComponentData<ProjectM.ServantConvertable>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantConvertableAuthoring
	System.Void .ctor()

		base..ctor()
		return


