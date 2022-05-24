Type: DestroyUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void Destroy(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.DestroyDebugReason debugReason)
		ulong local3 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.DestroyTagEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void DestroyWithReason(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.DestroyReason reason, ProjectM.DestroyDebugReason debugReason)
		ulong local4 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.DestroyTagEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void Destroy(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities, ProjectM.DestroyReason reason, ProjectM.DestroyDebugReason debugReason)
		System.Int32 m_Length = entities.m_Length
		ulong local5 = 0

		if (m_Length > 0)

		    Unity.Entities.Entity entity = .CreateEntity()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = .AddComponentData<ProjectM.DestroyTagEvent>()

		    if (m_Length == 0)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void Destroy(Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Entities.Entity entity, ProjectM.DestroyDebugReason debugReason)
		ulong local4 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		.AddComponent<ProjectM.DestroyTagEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void DestroyWithReason(Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Entities.Entity entity, ProjectM.DestroyReason reason, ProjectM.DestroyDebugReason debugReason)
		ulong local4 = 0

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		commandBuffer.AddComponent<ProjectM.DestroyTagEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void Destroy(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, ProjectM.DestroyDebugReason debugReason)
		ulong local4 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void DestroyWithReason(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, ProjectM.DestroyReason reason, ProjectM.DestroyDebugReason debugReason)
		ulong local4 = 0

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void Destroy(Unity.Entities.EntityCommandBuffer/ParallelWriter commandBuffer, System.Int32 threadIndex, Unity.Entities.Entity entity, ProjectM.DestroyReason reason, ProjectM.DestroyDebugReason debugReason)
		ulong local5 = 0

		Unity.Entities.Entity entity = commandBuffer.CreateEntity(threadIndex) //(Int32 sortKey)

		commandBuffer.AddComponent<ProjectM.DestroyTagEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.DestroyUtility
	static System.Void Destroy(EntityCommandBufferSafe/ParallelWriter commandBuffer, System.Int32 threadIndex, Unity.Entities.Entity entity, ProjectM.DestroyReason reason, ProjectM.DestroyDebugReason debugReason)
		ulong local5 = 0

		Unity.Entities.Entity entity = commandBuffer.CreateEntity(threadIndex) //(Int32 sortKey)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return


