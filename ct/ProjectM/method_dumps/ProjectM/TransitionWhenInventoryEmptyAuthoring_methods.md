Type: TransitionWhenInventoryEmptyAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TransitionWhenInventoryEmptyAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.SpawnChainTransitionId transitionId = this.TransitionId
		ulong local5 = 0

		System.Boolean boolean = ProjectM.SpawnChainData/TransitionId.TryConvert(transitionId, local5) //(SpawnChainTransitionId transitionId, TransitionId& convertedId)

		if (boolean != False)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.TransitionWhenInventoryIsEmpty>(entity, local5) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TransitionWhenInventoryEmptyAuthoring
	System.Void .ctor()

		base..ctor()
		return


