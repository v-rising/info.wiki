Type: ScrollingCombatTextMessage


	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessage
	static Unity.Entities.Entity CreateLocal(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity sctPrefab, Unity.Collections.FixedString512 text, Unity.Mathematics.float3 position, Unity.Mathematics.float3 color, Unity.Entities.Entity entity, System.Single value, ProjectM.PrefabGUID sctType)

		Unity.Entities.Entity entity = .Instantiate(sctPrefab) //(Entity srcEntity)
		System.Single single = position.z
		ulong local12 = 0
		  = single.
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local15 = 0
		  = local13.

		[instruction error - managed method being called is null]
		ulong local16 = 0
		  = local13.

		[instruction error - managed method being called is null]
		System.Int64 local17 = 4
		System.Int32 128 = 128
		  = text.
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17.m_value = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 0

		local17.SetComponentData<ProjectM.ScrollingCombatTextMessage>(entity, local15) //(Entity entity, T componentData)
		System.Single single2 = position.z

		local17.SetComponentData<Unity.Transforms.Translation>()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessage
	static Unity.Entities.Entity CreateLocal(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity sctPrefab, Unity.Collections.FixedString512 text, Unity.Mathematics.float3 position, Unity.Mathematics.float3 color, Unity.Entities.Entity entity, System.Single value, ProjectM.PrefabGUID sctType)

		Unity.Entities.Entity entity = commandBuffer.Instantiate(sctPrefab) //(Entity e)
		System.Single single = position.z
		ulong local12 = 0
		  = single.
		ulong local13 = 0

		[instruction error - managed method being called is null]
		  = local13.

		[instruction error - managed method being called is null]
		ulong local16 = 0
		  = local13.

		[instruction error - managed method being called is null]
		System.Int64 local17 = 4
		System.Int32 128 = 128
		  = text.
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17.m_value = constant16
		local17. = 
		local17. = constant16
		local17. = 
		local17. = constant16
		local17. = 0

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		System.Single single2 = position.z

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessage
	static Unity.Entities.Entity Create(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity sctPrefab, ProjectM.AssetGuid text, Unity.Mathematics.float3 position, Unity.Mathematics.float3 color, Unity.Entities.Entity entity, System.Single value, ProjectM.PrefabGUID sctType, Unity.Entities.Entity user)
		ulong local12 = 0
		ulong local13 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local12 == 0)

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ControlledBy>(local13, local12, local12) //(EntityManager entityManager, Entity entity, T& component)
		endif
        

		System.Boolean boolean2 = local13.HasComponent<ProjectM.Network.User>(local12) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181537131
        endif

		Unity.Entities.Entity entity = commandBuffer.Instantiate(sctPrefab) //(Entity e)
		  = entity.

		System.Guid guid = .ToGuid()

		[instruction error - managed method being called is null]
		System.Byte byte = guid._d

		[instruction error - managed method being called is null]
		ulong local26 = 0
		  = byte.

		[instruction error - managed method being called is null]
		System.Int32 128 = 128

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181537131:
		ulong local33 = 0
		return local33



	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessage
	static Unity.Entities.Entity Create(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity sctPrefab, System.Single value, ProjectM.PrefabGUID sctType, Unity.Mathematics.float3 position, Unity.Entities.Entity target, Unity.Entities.Entity source, ProjectM.PrefabGUID sourceObjectType, System.Single bloodQuality, Unity.Entities.Entity targetUser, Unity.Entities.Entity sourceUser)
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.ComponentType.op_Inequality(local16, local14) //(ComponentType lhs, ComponentType rhs)

		if (boolean == False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ControlledBy>(local16, local14, local15) //(EntityManager entityManager, Entity entity, T& component)
		endif
        
		ulong local20 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		[instruction error - managed method being called is null]

		if (workingSet != constant15)
            goto INSN_181536699
        endif

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ControlledBy>()

		INSN_181536699:

		System.Boolean boolean4 = local20.HasComponent<ProjectM.Network.User>()

		System.Boolean boolean5 = local20.HasComponent<ProjectM.Network.User>(local15) //(Entity entity)

		if ( != local15)
            goto INSN_1815366E1
        endif

		if (boolean5 == False)
            goto INSN_181536962
        endif

		INSN_1815366E1:

		Unity.Entities.Entity entity = commandBuffer.Instantiate(sctPrefab) //(Entity e)
		  = sctPrefab.

		[instruction error - managed method being called is null]
		  = entity.

		[instruction error - managed method being called is null]
		  = entity.
		  = .
		System.Guid empty = System.Guid.Empty

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		  = sctPrefab.

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_18153692F
        endif

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_18153692F:

		if ( == 0)
            goto INSN_181536962
        endif

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181536962:
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessage
	static Unity.Entities.Entity Create(EntityCommandBufferSafe commandBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy, Unity.Entities.Entity sctPrefab, System.Single value, ProjectM.PrefabGUID sctType, Unity.Mathematics.float3 position, Unity.Entities.Entity target, Unity.Entities.Entity source, ProjectM.PrefabGUID sourceObjectType, System.Single bloodQuality)
		ulong local10 = 0
		ulong local12 = 0
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local14 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = getControlledBy.HasComponent(local10) //(Entity entity)

		if (boolean != False)

		    ProjectM.ControlledBy item = getControlledBy.Item
		endif
        

		System.Boolean boolean2 = getControlledBy.HasComponent(local10) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181536ACF
        endif

		ProjectM.ControlledBy item2 = getControlledBy.Item

		INSN_181536ACF:
		ulong local19 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item2 == 0)
            goto INSN_181536B08
        endif
		ulong local21 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item2 == 0)
            goto INSN_181536B08
        endif

		INSN_181536B08:

		Unity.Entities.Entity entity = commandBuffer.Instantiate(sctPrefab) //(Entity e)
		System.Int32 m_TypeIndex = getControlledBy.m_TypeIndex

		[instruction error - managed method being called is null]
		  = m_TypeIndex.

		[instruction error - managed method being called is null]
		  = m_TypeIndex.
		  = .
		System.Guid empty = System.Guid.Empty

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		System.Int32 m_TypeIndex2 = getControlledBy.m_TypeIndex

		[instruction error - managed method being called is null]
		ulong local38 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (m_TypeIndex2 == 0)
            goto INSN_181536D6D
        endif

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181536D6D:
		ulong local41 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (m_TypeIndex2 == 0)
            goto INSN_181536DB0
        endif

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181536DB0:
		return entity


