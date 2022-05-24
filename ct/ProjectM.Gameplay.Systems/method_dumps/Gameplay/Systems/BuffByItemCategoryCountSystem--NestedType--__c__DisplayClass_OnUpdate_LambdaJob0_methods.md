Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.InventoryChangedEvent& evt)
		ulong local2 = 0
		Unity.Entities.Entity entity = evt.Entity

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = this.

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .TryGetValue()

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 != False)

		                Unity.Entities.DynamicBuffer`1<T> item = .Item

		                T item2 = .Item
		                ulong local17 = 0
		                  = .

		                System.Int32 length = .Length

		                if (length > 0)

		                    T item3 = .Item
		                    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap

		                    System.Int32 int32 = ProjectM.InventoryUtilities.ItemOfCategoryCount()
		                    Unity.Entities.Entity entity2 = evt.Entity

		                    System.Boolean boolean5 = .HasComponent(entity2) //(Entity entity)

		                    if (boolean5 != False)

		                        T item4 = .Item

		                        System.Boolean boolean6 = .HasComponent()

		                        if (boolean6 != False)

		                            ProjectM.SpellTarget item5 = .Item
		                            ulong local32 = 0
		                              = this.

		                            System.Boolean boolean7 = ProjectM.InventoryUtilities.TryGetInventory()

		                            if (boolean7 != False)
		                                Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData> getItemData = this.getItemData

		                                System.Int32 int322 = ProjectM.InventoryUtilities.ItemOfCategoryCount()
		                                int32 += int322
		                            endif
                                    
		                            Unity.Entities.Entity entity3 = evt.Entity
		                            System.Int64 local42 = 255
		                              = this.

		                            System.Boolean boolean8 = ProjectM.BuffUtility.TryGetBuff()

		                            if (int32 == 0)
                                        goto INSN_181CD55BA
                                    endif

		                            if (boolean8 != False)
                                        goto INSN_181CD54F0
                                    endif

		                            Unity.Entities.Entity item6 = .Item
		                            ulong local50 = 0
		                            System.Int32 2 = 2

		                            System.Boolean boolean9 = ProjectM.BuffUtility.TrySpawnBuff()

		                            INSN_181CD54F0:

		                            T item7 = .Item

		                            if (constant64 == int32)
                                        goto INSN_181CD55EB
                                    endif
		                            EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer

		                            ProjectM.BuffUtility.SetBuffStacks()

		                            .set_Item()

		                            INSN_181CD55BA:

		                            if (constant68 == 0)
                                        goto INSN_181CD55EB
                                    endif
		                            EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer

		                            System.Boolean boolean10 = ProjectM.BuffUtility.TryRemoveBuff()

		                            INSN_181CD55EB:
		                            local17 += 1

		                            System.Int32 length2 = .Length
		                        endif
                                
		                    endif
                            
		                endif
                        
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(Gameplay.Systems.BuffByItemCategoryCountSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.getBuffByItemCategoryCount = constant1
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer = displayClass.getInventoryBuffer
		this.getInventoryBuffer = getInventoryBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getInventoryOwner.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner = displayClass.getInventoryOwner
		this.getInventoryOwner = getInventoryOwner
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.getInventoryOwner.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getItemData.m_Cache
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData> getItemData = displayClass.getItemData
		this.getItemData = getItemData
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		this.getItemData.m_Cache = m_Cache2
		  = displayClass.
		this.getAttachedBuffer = getAttachedBuffer
		this. = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getPrefabGuid.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = displayClass.getPrefabGuid
		this.getPrefabGuid = getPrefabGuid
		this.getPrefabGuid.m_Cache = m_Cache3
		System.Int64 local11 = 2
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = m_Cache3
		this.getBuffComponentFuncs = getPrefabGuid
		this.getBuffComponentFuncs = local11
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(Gameplay.Systems.BuffByItemCategoryCountSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.getBuffByItemCategoryCount = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer = this.getInventoryBuffer
		displayClass.getInventoryBuffer = getInventoryBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getInventoryOwner.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner = this.getInventoryOwner
		displayClass.getInventoryOwner = getInventoryOwner
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.getInventoryOwner.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getItemData.m_Cache
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData> getItemData = this.getItemData
		displayClass.getItemData = getItemData
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = this.getAttachedBuffer
		displayClass.getItemData.m_Cache = m_Cache2
		  = this.
		displayClass.getAttachedBuffer = getAttachedBuffer
		displayClass. = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getPrefabGuid.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = this.getPrefabGuid
		System.Int64 local11 = 2
		displayClass.getPrefabGuid = getPrefabGuid
		displayClass.getPrefabGuid.m_Cache = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = m_Cache3
		displayClass.getBuffComponentFuncs = getPrefabGuid
		displayClass.getBuffComponentFuncs = local11
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.InventoryChangedEvent inventoryChangedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(Gameplay.Systems.BuffByItemCategoryCountSystem componentSystem, Gameplay.Systems.BuffByItemCategoryCountSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffByItemCategoryCountSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.BuffByItemCategoryCount> bufferFromEntity = .GetBufferFromEntity<ProjectM.BuffByItemCategoryCount>()
		  = bufferFromEntity.
		this._BufferFromEntity_BuffByItemCategoryCount_0 = constant15
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ItemData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ItemData_1 = constant19
		this._ComponentDataFromEntity_ItemData_1.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Mounter_2 = constant23
		this._ComponentDataFromEntity_Mounter_2.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_SpellTarget_3 = constant26
		this._ComponentDataFromEntity_SpellTarget_3.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_4 = constant28
		this._ComponentDataFromEntity_Buff_4.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/Gameplay.Systems.RunWithoutJobSystem_00000010$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


