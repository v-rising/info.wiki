Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DestroyAfterTimeOnInventoryChange& inventoryChange, ProjectM.InventoryOwner& inventoryOwner)
		ulong local4 = 0

		if (inventoryChange.Triggered == local4)
		      = this.
		    ulong local6 = 0

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean != False)
		        System.Int32 17 = 17

		        if (boolean > False)
		            System.Int64 local8 = 0x3FD1
		             += local8
		            System.Int64 local9 = constant13 * 31
		            local8 += 31
		            local9 += 17
		            entity += local9
		            System.Int64 local10 = entity * 31

		            if (boolean == False)
		            endif
                    

		            if (inventoryChange.Initialized != local6)

		                if (inventoryChange.Hash != 17)
		                    inventoryChange.Hash = 17
		                    inventoryChange.Triggered = True

		                    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		                    if (boolean2 != False)
                                goto INSN_181DB5C4D
                            endif

		                    .AddComponent<ProjectM.DestroyAfterDuration>()
		                endif
                        
		                return

		                INSN_181DB5C4D:

		                T item = .Item

		                if (boolean2 > False)

		                    .SetComponent<ProjectM.DestroyAfterDuration>()
		                endif
                        
		                inventoryChange.Hash = 17
		                inventoryChange.Initialized = True



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/<>c__DisplayClass3_0& displayClass)
		System.Double elapsedTime = displayClass.elapsedTime
		  = displayClass.
		this.elapsedTime = elapsedTime
		this.getInventory = constant1
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/<>c__DisplayClass3_0& displayClass)
		System.Double elapsedTime = this.elapsedTime
		  = this.
		displayClass.elapsedTime = elapsedTime
		displayClass.getInventory = constant1
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DestroyAfterTimeOnInventoryChange destroyAfterTimeOnInventoryChange = .For(local5) //(Int32 i)

		    ProjectM.InventoryOwner inventoryOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem componentSystem, ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyAfterDurationOnInventoryChangeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DestroyAfterDuration> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DestroyAfterDuration>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DestroyAfterDuration_0 = constant10
		this._ComponentDataFromEntity_DestroyAfterDuration_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000113E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.DestroyAfterDurationOnInventoryChangeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


