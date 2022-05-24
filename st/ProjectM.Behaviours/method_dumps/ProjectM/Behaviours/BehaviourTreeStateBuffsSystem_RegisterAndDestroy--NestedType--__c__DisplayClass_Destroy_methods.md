Type: <>c__DisplayClass_Destroy


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	System.Void OriginalLambdaBody(ProjectM.Behaviours.BehaviourTreeStateChangedEvent& evt)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Int32 length = .Length

		ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer item3 = .Item

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    ProjectM.PrefabGUID item4 = .Item
		    System.Int32 local13 = item4.GuidHash

		    System.Boolean boolean2 = ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy.BuffShouldExistInState()

		    if (boolean2 != False)
                goto INSN_180B70ED6
            endif

		    ProjectM.Shared.DestroyUtility.Destroy()
		endif
        

		.RemoveAtSwapBack(length) //(Int32 index)

		INSN_180B70ED6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/<>c__DisplayClass1_0& displayClass)
		Unity.Entities.EntityCommandBuffer destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	System.Void WriteToDisplayClass(ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/<>c__DisplayClass1_0& displayClass)
		displayClass.destroyCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Behaviours.BehaviourTreeStateChangedEvent behaviourTreeStateChangedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy componentSystem, ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BehaviourTreeStateBuffsSystem_RegisterAndDestroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BehaviourTreeStateBuffsBuffer_0 = constant12
		this. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_BehaviourTreeStateActiveBuffsBuffer_1 = constant16
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_2 = constant18
		this._ComponentDataFromEntity_PrefabGUID_2.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy/ProjectM.Behaviours.RunWithoutJobSystem_00000516$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy <>c__DisplayClass_Destroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy>()
		return


