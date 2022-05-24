Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Hybrid.HybridModelUser& hybridModelUser)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_184701191
        endif

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 != False)
            goto INSN_18470117C
        endif

		this.AddComponent<ProjectM.RagdollDriven>()

		INSN_18470117C:

		.Add()

		INSN_184701191:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1& displayClass)
		ProjectM.DeadSequenceSystem/<>c__DisplayClass4_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		  = displayClass.
		this.ragdollifiedEntities = constant1
		this.commandBuffer = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1& displayClass)
		displayClass.CS$<>8__locals1.commandBuffer = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> ragdollifiedEntities = this.ragdollifiedEntities
		displayClass.ragdollifiedEntities = ragdollifiedEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModelUser hybridModelUser = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DeadSequenceSystem componentSystem, ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DeadSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_1& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HybridRagdoll> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.HybridRagdoll>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_HybridRagdoll_0 = constant13
		this._ComponentDataFromEntity_HybridRagdoll_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RagdollDriven> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.RagdollDriven>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_RagdollDriven_1 = constant15
		this._ComponentDataFromEntity_RagdollDriven_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000089E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


