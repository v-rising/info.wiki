Type: AbilityUtilitiesServer


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityUtilitiesServer
	static System.Void SpawnInitialAbilityGroupSlots(Unity.Entities.Entity abilityBarEntity, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilityGroupSlots, ProjectM.AbilityBarInitializationState& initState, EntityCommandBufferSafe spawnCommandBuffer, Unity.Entities.Entity abilityGroupSlotPrefab)

		if (constant11 == 0)
		    ulong local5 = 0

		    System.Int32 length = abilityGroupSlots.Length

		    if (length > 0)

		        T item = .Item

		        Unity.Entities.Entity entity = spawnCommandBuffer.Instantiate()

		        ProjectM.SpawnUtility.DisableSpawned()

		        ..ctor(abilityBarEntity) //(Entity parent)

		        spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		          = entity.

		        [instruction error - managed method being called is null]
		          = entity.

		        ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(True) //(Boolean value)

		        spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		        local5 += 1

		        System.Int32 length2 = abilityGroupSlots.Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityUtilitiesServer
	static System.Boolean TryGetAbilityGroupState(Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getGroupSlotBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot, Unity.Entities.Entity abilityBarEntity, ProjectM.PrefabGUID abilityGroupGuid, Unity.Entities.Entity& abilityGroupEntity)
		System.Int32 local5 = abilityGroupGuid.GuidHash
		ulong local6 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item2 = .Item
		      = .

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local15 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull != 0)

		        T item3 = .Item
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_180FADF3C
                endif
		    endif
            
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local22 = 0
		return local22

		INSN_180FADF3C:

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityUtilitiesServer
	static System.Boolean TryGetAbilityGroupState(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity abilityBarEntity, ProjectM.PrefabGUID abilityGroupGuid, Unity.Entities.Entity& abilityGroupEntity)
		System.Int32 local4 = abilityGroupGuid.GuidHash

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>(abilityBarEntity) //(Entity entity)
		ulong local7 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull != 0)

		        ProjectM.AbilityGroupSlot componentData = syncedEntityOrNull.GetComponentData<ProjectM.AbilityGroupSlot>(syncedEntityOrNull) //(Entity entity)
		        ProjectM.PrefabGUID _Value = componentData.GroupGuid._Value

		        [instruction error - managed method being called is null]

		        if (componentData != 0)
                    goto INSN_180FAE0D3
                endif
		    endif
            
		    local7 += 1

		    System.Int32 length2 = syncedEntityOrNull.Length
		endif
        
		ulong local19 = 0
		abilityGroupEntity.Index = local19
		return local19

		INSN_180FAE0D3:
		abilityGroupEntity.Index = GetComponentData

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityUtilitiesServer
	static System.Boolean ValidateAbilityExists(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Entities.Entity abilityBarEntity, ProjectM.PrefabGUID abilityGroupGuid, Unity.Entities.Entity& abilityGroupEntity)
		System.Int32 local5 = abilityGroupGuid.GuidHash
		ulong local6 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local14 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull != 0)

		        ProjectM.AbilityGroupSlot componentData = syncedEntityOrNull.GetComponentData<ProjectM.AbilityGroupSlot>(syncedEntityOrNull) //(Entity entity)
		        ProjectM.PrefabGUID _Value = componentData.GroupGuid._Value

		        [instruction error - managed method being called is null]

		        if (componentData != 0)
                    goto INSN_180FAE2B7
                endif
		    endif
            
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Boolean boolean = prefabMap.ContainsKey()

		if (boolean == False)
            goto INSN_180FAE2D4
        endif

		ProjectM.AbilityUtilitiesServer.InstantiateAbilityGroupWithHiddenSlot()

		INSN_180FAE2B7:

		[instruction error - managed method being called is null]

		if (1 == 0)
            goto INSN_180FAE273
        endif

		INSN_180FAE2D4:
		ulong local27 = 0
		return local27



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityUtilitiesServer
	static System.Void InstantiateAbilityGroupWithHiddenSlot(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Entities.Entity abilityBarEntity, ProjectM.PrefabGUID abilityGroupGuid, Unity.Entities.Entity& abilityGroupEntity)
		System.Int32 local5 = abilityGroupGuid.GuidHash
		ulong local6 = 0

		ProjectM.AbilityUtilitiesServer.InstantiateAbilityGroup()

		Unity.Entities.Entity item = prefabMap.Item

		Unity.Entities.Entity entity = prefabMap.Instantiate(item) //(Entity srcEntity)

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>(item) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		ProjectM.ModifiablePrefabGUID modifiablePrefabGUID = ProjectM.ModifiablePrefabGUID.Create()

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(True) //(Boolean value)
		ulong local19 = 0

		[instruction error - managed method being called is null]
		  = modifiableBool.

		.SetComponentData<ProjectM.AbilityGroupSlot>(entity, local19) //(Entity entity, T componentData)
		ulong local20 = 0

		..ctor(abilityBarEntity) //(Entity parent)

		.SetComponentData<ProjectM.Attach>(entity, local20) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer2 = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		System.Int32 m_InternalCapacity = buffer2.m_InternalCapacity

		System.Int32 int32 = m_InternalCapacity.Add(entity) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityUtilitiesServer
	static System.Void InstantiateAbilityGroup(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Entities.Entity abilityBarEntity, ProjectM.PrefabGUID abilityGroupGuid, Unity.Entities.Entity& abilityGroupEntity, System.Int32 slotIndex)
		System.Int32 local6 = abilityGroupGuid.GuidHash

		Unity.Entities.Entity item = prefabMap.Item

		Unity.Entities.Entity entity = prefabMap.Instantiate(item) //(Entity srcEntity)

		[instruction error - managed method being called is null]
		  = entity.

		.SetComponentData<ProjectM.AbilityGroupState>()

		.SetComponentData<ProjectM.EntityOwner>()

		[instruction error - managed method being called is null]
		  = entity.

		.SetComponentData<ProjectM.EntityCreator>()
		ulong local15 = 0

		..ctor(abilityBarEntity) //(Entity parent)

		.SetComponentData<ProjectM.Attach>(entity, local15) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupStartAbilitiesBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupStartAbilitiesBuffer>(entity) //(Entity entity)

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		if (nativeArray > 0)
		    System.Void* local20 = nativeArray.m_Buffer

		    Unity.Entities.Entity item2 = prefabMap.Item

		    Unity.Entities.Entity entity2 = prefabMap.Instantiate(item2) //(Entity srcEntity)

		    ProjectM.AbilityState componentData = prefabMap.GetComponentData<ProjectM.AbilityState>(item2) //(Entity entity)
		    ulong local26 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.NetworkedEntity groupEntity = componentData.GroupEntity

		    .SetComponentData<ProjectM.AbilityState>(entity2, local26) //(Entity entity, T componentData)

		    .SetComponentData<ProjectM.EntityOwner>()

		    [instruction error - managed method being called is null]
		    System.Int32 version = groupEntity._Entity.Version

		    .SetComponentData<ProjectM.EntityCreator>()
		    ulong local30 = 0

		    ..ctor(abilityBarEntity) //(Entity parent)

		    .SetComponentData<ProjectM.Attach>(entity2, local30) //(Entity entity, T componentData)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer2 = .GetBuffer<ProjectM.AbilityStateBuffer>(entity2) //(Entity entity)

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity = buffer2.m_InternalCapacity

		    System.Int32 int32 = .Add()
		endif
        
		nativeArray.m_Buffer = entity
		return


