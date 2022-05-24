Type: PhysicsChildAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsChildAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		UnityEngine.GameObject parent = this.Parent

		Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(parent) //(Object uobject)
		ulong local7 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (primaryEntity == 0)

		    System.Boolean boolean = .AddComponentData<ProjectM.Physics.PhysicsParent>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsChildAuthoring
	System.Void .ctor()

		base..ctor()
		return


