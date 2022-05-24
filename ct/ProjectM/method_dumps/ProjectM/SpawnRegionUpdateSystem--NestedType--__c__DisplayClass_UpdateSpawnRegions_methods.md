Type: <>c__DisplayClass_UpdateSpawnRegions


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions
	System.Void OriginalLambdaBody(Unity.Entities.Entity spawnRegionEntity, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnRegion_ActiveEntities>& activeEntities, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnRegionSpawnSlotEntry>& spawnSlots, ProjectM.SpawnRegion& spawnRegion, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnPointBuffer>& spawnPoints)
		ulong local6 = 0
		ulong local7 = 0

		if ( > local6)

		    System.Int32 length = activeEntities.Length

		    if (length > 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        T item = activeEntities.Item

		        [instruction error - managed method being called is null]

		        if (item != 0)

		            T item2 = activeEntities.Item
		              = .
		            //UNKNOWN CLASS OFFSET READ HERE

		            activeEntities.set_Item()
		        endif
                
		        local7 += 1

		        System.Int32 length2 = activeEntities.Length
		    endif
            
		    local7 += 1
		    local7 += 16
		endif
        

		System.Int32 length3 = .Length
		System.Int64 local15 = 1
		System.UInt32 local17 = local15 + 1

		..ctor()

		if ( <= local7)
            goto INSN_181C2445D
        endif

		System.Int32 length4 = activeEntities.Length

		if (length4 <= 0)
            goto INSN_181C2444C
        endif

		T item3 = activeEntities.Item
		  = .

		[instruction error - managed method being called is null]

		if (item3 == 0)
            goto INSN_181C24433
        endif

		T item4 = .Item
		  = .

		activeEntities.RemoveAt(local7) //(Int32 index)

		INSN_181C24433:
		local7 += 1

		System.Int32 length5 = activeEntities.Length

		INSN_181C2444C:
		local7 += 1
		local7 += 12

		INSN_181C2445D:

		System.Int32 length6 = activeEntities.Length

		if (length6 <= 0)
            goto INSN_181C244FB
        endif

		T item5 = activeEntities.Item
		  = .
		  = .

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
            goto INSN_181C244E6
        endif

		activeEntities.RemoveAt(local7) //(Int32 index)

		INSN_181C244E6:
		local7 += 1

		System.Int32 length7 = activeEntities.Length

		INSN_181C244FB:

		if ( <= local7)
            goto INSN_181C24689
        endif

		if (constant44 == local7)
            goto INSN_181C2466D
        endif

		System.Int32 length8 = activeEntities.Length

		if (length8 <= 0)
            goto INSN_181C24590
        endif

		T item6 = activeEntities.Item

		if ( == local7)
            goto INSN_181C2458C
        endif
		local7 += 1

		System.Int32 length9 = activeEntities.Length

		INSN_181C2458C:

		INSN_181C24590:

		T item7 = activeEntities.Item

		if ( != local7)
            goto INSN_181C2466D
        endif

		if (item7 == 0)
            goto INSN_181C2466D
        endif
		Unity.Mathematics.Random random = this.random
		System.UInt32 local33 = random.state
		this.random = local33
		System.UInt32 local35 = random.state

		local7.set_Item()

		INSN_181C2466D:
		local7 += 1
		local7 += 1

		INSN_181C24689:

		System.Int32 length10 = local7.Length

		if (length10 <= 0)
            goto INSN_181C24777
        endif

		T item8 = local7.Item

		if ( != 0)
            goto INSN_181C24728
        endif

		if ( >= 0)
            goto INSN_181C2474F
        endif

		INSN_181C24728:
		local7 += 1

		System.Int32 length11 = local7.Length
		return

		INSN_181C2474F:
		  = activeEntities.

		.Add()

		INSN_181C24777:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions
	System.Void ReadFromDisplayClass(ProjectM.SpawnRegionUpdateSystem/<>c__DisplayClass16_0& displayClass)
		System.Double elapsed = displayClass.elapsed
		this.elapsed = elapsed
		Unity.Mathematics.Random random = displayClass.random
		this.replaceEvents = constant1
		this.random = random
		Unity.Collections.NativeArray`1<ProjectM.DetachEntityFromSpawnerEvent> detachEvents = displayClass.detachEvents
		this.detachEvents = detachEvents
		Unity.Collections.NativeList`1<ProjectM.SpawnRegionUpdateSystem/QueuedSpawnRequest> queuedSpawnRequests = displayClass.queuedSpawnRequests
		this.queuedSpawnRequests = queuedSpawnRequests
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 88 = 88
		firstEntityIndex = chunkIndex

		ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.SpawnRegionSpawnSlotEntry> runtime_spawnSlots = runtimes.runtime_spawnSlots
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.SpawnPointBuffer> runtime_spawnPoints = runtimes.runtime_spawnPoints
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.SpawnRegion spawnRegion = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer3 = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions
	System.Void ScheduleTimeInitialize(ProjectM.SpawnRegionUpdateSystem componentSystem, ProjectM.SpawnRegionUpdateSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnRegionUpdateSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()


