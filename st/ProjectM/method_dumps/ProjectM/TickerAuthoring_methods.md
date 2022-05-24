Type: TickerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TickerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (this.TickOnSpawn != False)
		else
		endif
        
		System.Int32 maxTicks = this.MaxTicks

		System.Boolean boolean = .AddComponentData<ProjectM.Ticker>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerAuthoring
	System.Void OnValidate()

		if (this.MaxTicks < 1)
		    this.MaxTicks = 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TickerAuthoring
	System.Void .ctor()
		this.TimeBetweenTicks = 1
		this.MaxTicks = 3

		base..ctor()
		return


