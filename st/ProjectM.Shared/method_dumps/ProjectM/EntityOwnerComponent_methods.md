Type: EntityOwnerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityOwnerComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.EntityOwner>(entity, local4) //(Entity entity, T componentData)
		ulong local6 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.EntityCreator>(entity, local6) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityOwnerComponent
	System.Void .ctor()

		base..ctor()
		return


