Type: BloodBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BloodBuff' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Boolean boolean = .AddComponent(entity, componentType) //(Entity entity, ComponentType componentType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.BloodBuff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


