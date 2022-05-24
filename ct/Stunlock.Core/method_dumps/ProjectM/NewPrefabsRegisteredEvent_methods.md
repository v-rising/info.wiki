Type: NewPrefabsRegisteredEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.NewPrefabsRegisteredEvent
	static System.Void SpawnMidFrame(Unity.Entities.EntityManager entityManager)
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.NewPrefabsRegisteredEvent>()
		local1[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local1) //(ComponentType[] types)

		.SetComponentData<ProjectM.NewPrefabsRegisteredEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NewPrefabsRegisteredEvent
	static System.Void SpawnFromConversionGroup(Unity.Entities.EntityManager entityManager)
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.NewPrefabsRegisteredEvent>()
		local1[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local1) //(ComponentType[] types)
		ulong local5 = 0

		.SetComponentData<ProjectM.NewPrefabsRegisteredEvent>(entity, local5) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()


