Type: AmplifyBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AmplifyBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.AmplifyBuff>()

		if (this.StackIncrease != False)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.AmplifyStackModifier>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AmplifyBuffComponent
	System.Void .ctor()
		this.StackIncreaseModifier = 1
		this.Amplify = 0.25

		base..ctor()
		return


