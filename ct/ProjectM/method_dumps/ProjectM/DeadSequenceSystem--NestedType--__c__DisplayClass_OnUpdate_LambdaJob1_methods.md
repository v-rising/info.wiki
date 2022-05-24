Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DeadSequence& deadSequence, ProjectM.Dead& dead, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local6 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		        System.Double serverTimeOfDeath = dead.ServerTimeOfDeath

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    endif
            

		    System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (boolean2 != False)
                goto INSN_181B28294
            endif

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
                goto INSN_181B28294
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean3 = .TryGetValue()

		    if (boolean3 == False)
                goto INSN_181B28294
            endif
		    System.Double serverTimeOfDeath2 = dead.ServerTimeOfDeath

		    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()

		    INSN_181B28294:

		    .SetComponent<ProjectM.DeadSequence>()

		    ProjectM.DeadSequenceSystem.DestroyDeathSequences()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1& displayClass)
		ProjectM.DeadSequenceSystem/<>c__DisplayClass4_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.CS$<>8__locals1.prefabMap
		  = displayClass.
		this.prefabMap = prefabMap
		this.ragdollifiedEntities = constant1
		this.commandBuffer = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.CS$<>8__locals1.serverTime = constant1
		displayClass.CS$<>8__locals1.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.CS$<>8__locals1.prefabMap = prefabMap
		Unity.Collections.NativeList`1<Unity.Entities.Entity> ragdollifiedEntities = this.ragdollifiedEntities
		displayClass.ragdollifiedEntities = ragdollifiedEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Dead> runtime_dead = runtimes.runtime_dead
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DeadSequence deadSequence = .For(local5) //(Int32 i)

		    ProjectM.Dead dead = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.DeadSequenceSystem componentSystem, ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DeadSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000008A7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


