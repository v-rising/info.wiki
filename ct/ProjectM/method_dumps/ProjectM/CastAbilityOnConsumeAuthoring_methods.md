Type: CastAbilityOnConsumeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CastAbilityOnConsumeAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent> abilityPrefab = this.AbilityPrefab

		System.Boolean isReferenceSet = abilityPrefab.IsReferenceSet

		if (isReferenceSet != False)
		    ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent> abilityPrefab2 = this.AbilityPrefab

		    ProjectM.PrefabGUID prefabGUID = abilityPrefab2.GetPrefabGUID()
		    System.Int32 local10 = prefabGUID.GuidHash

		    System.Boolean boolean = .AddComponentData<ProjectM.CastAbilityOnConsume>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastAbilityOnConsumeAuthoring
	System.Void .ctor()

		base..ctor()
		return


