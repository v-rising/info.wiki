Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DestroyBuffOnDamageTaken& destroyBuffOnDamageTaken, ProjectM.Buff& buff)
		ulong local4 = 0
		ulong local5 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local4)
		    ulong local6 = 0
		    ulong local7 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray = local6.GetNativeArray<ProjectM.StatChangeEvent>()

		    if (nativeArray > 0)
		        System.Void* local10 = nativeArray.m_Buffer
		        System.Int32 16 = 16

		        System.Boolean boolean = local6.HasFlag(16) //(StatChangeFlag flag)

		        if (boolean != False)

		            if (constant11 != 0)
		            endif
                    
		            System.Int32 32 = 32

		            System.Boolean boolean2 = local6.HasFlag(32) //(StatChangeFlag flag)

		            if (boolean2 == False)

		                if (constant7 < local7)

		                    [instruction error - managed method being called is null]

		                    if (boolean2 == False)

		                        ProjectM.Shared.DestroyUtility.DestroyWithReason()
		                    endif
                            
		                     += 40

		                    if (boolean2 == False)
		                    endif
                            
		                    local5 += 1
		                    local6 += 32
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DestroyBuffOnDamageTakenSystem/<>c__DisplayClass2_0& displayClass)
		this.healthChangeChunks = constant1
		Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> healthChangeEventType = displayClass.healthChangeEventType
		this.healthChangeEventType = healthChangeEventType
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DestroyBuffOnDamageTakenSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.healthChangeChunks = constant1
		Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> healthChangeEventType = this.healthChangeEventType
		displayClass.healthChangeEventType = healthChangeEventType
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DestroyBuffOnDamageTaken destroyBuffOnDamageTaken = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DestroyBuffOnDamageTakenSystem componentSystem, ProjectM.DestroyBuffOnDamageTakenSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyBuffOnDamageTakenSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000003BE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DestroyBuffOnDamageTakenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


