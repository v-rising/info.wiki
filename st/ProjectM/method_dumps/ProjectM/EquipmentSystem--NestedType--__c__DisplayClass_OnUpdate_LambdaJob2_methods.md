Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.EquipmentSetBuff>& equipmentSetBuffs, ProjectM.Equipment& equipment)
		ulong local4 = 0
		ulong local5 = 0

		this.Clear()

		.Clear()

		.Clear()

		equipment.GetAllEquipmentEntities()

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.Entity item2 = this.Item

		        System.Boolean boolean2 = .HasComponent(item2) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.Entity item3 = this.Item

		            T item4 = this.Item
		              = .
		              = .
		              = .

		            if (item4 != 0)
                        goto INSN_1846858C6
                    endif
		        endif
                

		        Unity.Entities.Entity item5 = this.Item

		        T item6 = .Item
		        ulong local18 = 0
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (item6 != 0)
                    goto INSN_1846858CA
                endif

		        System.Boolean boolean3 = .TryGetValue()
		        item5 += 1

		        .set_Item(local18, item5) //(TKey key, TValue value)

		        INSN_1846858C6:
		    endif
            
		    local5 += 1

		    System.Int32 length2 = this.Length
		endif
        

		Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()

		if (keyArray <= 0)
            goto INSN_184685A25
        endif
		System.Void* local24 = keyArray.m_Buffer

		System.Boolean boolean4 = .TryGetValue()

		if (boolean4 == False)
            goto INSN_184685A0E
        endif

		System.Int32 item7 = .Item

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_184685A0A
        endif

		Unity.Entities.DynamicBuffer`1<T> item8 = .Item
		ulong local29 = 0

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_184685A0A
        endif

		ProjectM.EquipmentSetElements item9 = .Item

		ProjectM.EquipmentSetElements item10 = .Item

		.Add()
		local29 += 1

		System.Int32 length4 = .Length

		INSN_184685A0A:

		INSN_184685A0E:

		if (local29 != length4)
            goto INSN_184685920
        endif

		INSN_184685A25:

		System.Int32 length5 = equipmentSetBuffs.Length

		T item11 = .Item
		ulong local37 = 0
		  = .

		System.Int32 length6 = .Length

		if (length6 <= 0)
            goto INSN_184685AB8
        endif

		ProjectM.PrefabGUID item12 = .Item
		System.Int32 local41 = entity.Index
		System.Int32 local42 = item12.GuidHash

		[instruction error - managed method being called is null]

		if (item12 != 0)
            goto INSN_184685B09
        endif
		local37 += 1

		System.Int32 length7 = .Length

		INSN_184685AB8:

		System.Boolean boolean6 = .HasComponent()

		if (boolean6 == False)
            goto INSN_184685AF7
        endif
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_184685AF7:

		equipmentSetBuffs.RemoveAt(length5) //(Int32 index)

		INSN_184685B09:
		ulong local48 = 0

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_184685D73
        endif
		ulong local50 = 0

		System.Int32 length9 = equipmentSetBuffs.Length

		if (length9 <= 0)
            goto INSN_184685BB3
        endif

		ProjectM.PrefabGUID item13 = .Item
		System.Int32 local53 = item13.GuidHash

		T item14 = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item14 != 0)
            goto INSN_184685BE0
        endif
		local50 += 1

		System.Int32 length10 = equipmentSetBuffs.Length

		INSN_184685BB3:

		ProjectM.PrefabGUID item15 = .Item
		System.Int32 local58 = item15.GuidHash

		System.Boolean boolean7 = .TryGetValue(local58, local5) //(TKey key, TValue& item)

		if (boolean7 != False)
            goto INSN_184685C00
        endif

		INSN_184685BE0:
		local48 += 1

		System.Int32 length11 = .Length

		INSN_184685C00:

		Unity.Entities.Entity entity = .Instantiate(local5) //(Entity e)
		ulong local63 = 0

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		..ctor(entity) //(Entity parent)

		[instruction error - managed method being called is null]
		  = local63.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		ProjectM.PrefabGUID item16 = .Item

		.AppendToBuffer<ProjectM.EquipmentSetBuff>()

		INSN_184685D73:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> equippedEntities = displayClass.equippedEntities
		Unity.Entities.LookupCache m_Cache = displayClass.getEquippableData.m_Cache
		this.equippedEntities = equippedEntities
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> buffsToAdd = displayClass.buffsToAdd
		this.buffsToAdd = buffsToAdd
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> setCounts = displayClass.setCounts
		this.setCounts = setCounts
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EquippableData> getEquippableData = displayClass.getEquippableData
		this.getEquippableData = getEquippableData
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability = displayClass.getDurability
		this.getEquippableData.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getDurability.m_Cache
		this.getDurability = getDurability
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.getDurability.m_Cache = m_Cache2
		  = displayClass.
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.EquipmentSetElements> equippableSetElements = displayClass.equippableSetElements
		this.equippableSetElements = equippableSetElements
		this. = m_Cache2
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Entities.LookupCache m_Cache = this.getEquippableData.m_Cache
		displayClass.equippedEntities = constant1
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> buffsToAdd = this.buffsToAdd
		displayClass.buffsToAdd = buffsToAdd
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> setCounts = this.setCounts
		displayClass.setCounts = setCounts
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EquippableData> getEquippableData = this.getEquippableData
		displayClass.getEquippableData = getEquippableData
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability = this.getDurability
		displayClass.getEquippableData.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getDurability.m_Cache
		displayClass.getDurability = getDurability
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.getDurability.m_Cache = m_Cache2
		  = this.
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.EquipmentSetElements> equippableSetElements = this.equippableSetElements
		displayClass.equippableSetElements = equippableSetElements
		displayClass. = m_Cache2
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Equipment equipment = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.EquipmentSystem componentSystem, ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EquipmentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buff_0 = constant10
		this._ComponentDataFromEntity_Buff_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_000004CD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


