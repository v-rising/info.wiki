Type: PathRecorderAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single pointDistance = this.PointDistance
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.PathRecorder>()

		Unity.Entities.DynamicBuffer`1<ProjectM.PathRecorderEntry> dynamicBuffer = .AddBuffer<ProjectM.PathRecorderEntry>()

		if (this.BufferSize > local5)

		    System.Int32 int32 = .Add()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PathRecorderAuthoring
	System.Void .ctor()

		base..ctor()
		return


