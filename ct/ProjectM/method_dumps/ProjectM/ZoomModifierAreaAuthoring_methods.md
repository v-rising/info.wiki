Type: ZoomModifierAreaAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single minZoomBonus = this.MinZoomBonus
		ulong local7 = 0
		ulong local9 = 0
		System.Int32 importance = this.Importance
		local5 = local6

		System.Boolean boolean = .AddComponentData<ProjectM.ZoomModifierArea>(entity, local9) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaAuthoring
	System.Void OnDrawGizmos()



	Generated Pseudocode:

	Declaring Type: ProjectM.ZoomModifierAreaAuthoring
	System.Void .ctor()
		this.LerpDuration = 1

		base..ctor()
		return


