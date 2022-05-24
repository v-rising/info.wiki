Type: ModifyMovementDuringCastComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyMovementDuringCastComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single outDuration = this.OutDuration
		ulong local5 = 0

		if (local5 > outDuration)
		    this.OutDuration = 0
		endif
        
		System.Single movementSpeedMultiplier = this.MovementSpeedMultiplier
		movementSpeedMultiplier = local8
		movementSpeedMultiplier = local9
		movementSpeedMultiplier = outDuration

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyMovementDuringCastData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyMovementDuringCastComponent
	System.Void .ctor()

		base..ctor()
		return


