Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.EntityOwner& entityOwner)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		endif
        

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_181B6027F
        endif

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_181B6027F
        endif

		T item2 = .Item

		T item3 = .Item
		ulong local10 = 0

		[instruction error - managed method being called is null]
		ulong local11 = 0

		Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		ulong local14 = 0

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		Unity.Entities.Entity entity2 = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		ProjectM.PrefabGUID item4 = .Item

		this.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181B6027F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BloodConsumeBuffDestroySystem/<>c__DisplayClass2_0& displayClass)
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BloodConsumeBuffDestroySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.spawnCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BloodConsumeBuffDestroySystem componentSystem, ProjectM.BloodConsumeBuffDestroySystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BloodConsumeBuffDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SpellTarget_0 = constant15
		this._ComponentDataFromEntity_SpellTarget_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Health_1 = constant19
		this._ComponentDataFromEntity_Health_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BloodConsumeSource> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.BloodConsumeSource>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_BloodConsumeSource_2 = constant23
		this._ComponentDataFromEntity_BloodConsumeSource_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_3 = constant25
		this._ComponentDataFromEntity_PrefabGUID_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000ADD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BloodConsumeBuffDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


