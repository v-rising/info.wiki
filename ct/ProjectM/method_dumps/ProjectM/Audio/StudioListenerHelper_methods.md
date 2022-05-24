Type: StudioListenerHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerHelper
	static System.Void DisableListener(Unity.Entities.ComponentSystem componentSystem, Unity.Entities.EntityManager entityManager)

		System.Boolean boolean = componentSystem.HasSingleton<ProjectM.Audio.FakeTurnOffStudioListener>()

		if (boolean == False)
		    Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'FakeTurnOffStudioListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local3[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerHelper
	static System.Void DisableListener(Unity.Entities.SystemBase systemBase, Unity.Entities.EntityManager entityManager)

		System.Boolean boolean = systemBase.HasSingleton<ProjectM.Audio.FakeTurnOffStudioListener>()

		if (boolean == False)
		    Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'FakeTurnOffStudioListener' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local3[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerHelper
	static System.Void EnableListener(Unity.Entities.ComponentSystem compSystem, Unity.Entities.EntityManager entityManager)

		System.Boolean boolean = compSystem.HasSingleton<ProjectM.Audio.FakeTurnOffStudioListener>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = compSystem.GetSingletonEntity<ProjectM.Audio.FakeTurnOffStudioListener>()

		    .DestroyEntity(singletonEntity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioListenerHelper
	static System.Void EnableListener(Unity.Entities.SystemBase systemBase, Unity.Entities.EntityManager entityManager)

		System.Boolean boolean = systemBase.HasSingleton<ProjectM.Audio.FakeTurnOffStudioListener>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = systemBase.GetSingletonEntity<ProjectM.Audio.FakeTurnOffStudioListener>()

		    .DestroyEntity(singletonEntity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()


