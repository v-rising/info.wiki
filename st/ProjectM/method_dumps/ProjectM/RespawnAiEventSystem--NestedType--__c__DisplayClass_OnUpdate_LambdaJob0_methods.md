Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RespawnAiEvent& evt)
		ulong local3 = 0

		if (constant6 != 0)

		    if (constant6 != 1)

		        if (constant6 == 2)
		            this.resetSpawners = True

		            .DestroyEntity(entity) //(Entity e)
		        else
		        else
		            System.Single single = evt.Position.z
		            ulong local6 = 0

		            Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()

		            System.Int32 length = .Length

		            if (length > 0)

		                T item = .Item

		                System.Boolean boolean = .HasComponent()

		                if (boolean != False)
		                    EntityCommandBufferSafe commandBuffer = this.commandBuffer

		                    ProjectM.Shared.DestroyUtility.Destroy()
		                endif
                        
		                local6 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RespawnAiEventSystem/<>c__DisplayClass3_0& displayClass)
		System.Boolean resetSpawners = displayClass.resetSpawners
		this.resetSpawners = resetSpawners
		this.collisionDetection = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RespawnAiEventSystem/<>c__DisplayClass3_0& displayClass)
		System.Boolean resetSpawners = this.resetSpawners
		displayClass.resetSpawners = resetSpawners
		displayClass.collisionDetection = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RespawnAiEvent respawnAiEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RespawnAiEventSystem componentSystem, ProjectM.RespawnAiEventSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RespawnAiEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiMove_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AiMove_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AiMove_Shared_0 = constant10
		this._ComponentDataFromEntity_AiMove_Shared_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000173C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


