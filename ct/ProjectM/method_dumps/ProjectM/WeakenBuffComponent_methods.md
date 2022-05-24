Type: WeakenBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.WeakenBuff>()

		if (this.StackIncrease != False)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.WeakenStackModifier>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffComponent
	System.Void .ctor()
		this.StackIncreaseModifier = 1
		this.Weaken = 0.25

		base..ctor()
		return


