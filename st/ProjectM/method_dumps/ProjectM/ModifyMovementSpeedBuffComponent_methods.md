Type: ModifyMovementSpeedBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyMovementSpeedBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single moveSpeed = this.MoveSpeed
		ulong local5 = 0
		System.Boolean multiplyAdd = this.MultiplyAdd
		ProjectM.CurveReference curve = this.Curve

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyMovementSpeedBuff>()

		if (this.StackIncrease != False)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.MovementSpeedStackModifier>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyMovementSpeedBuffComponent
	System.Void .ctor()
		this.StackIncreaseModifier = 1
		this.MoveSpeed = 1
		this.MultiplyAdd = True

		base..ctor()
		return


