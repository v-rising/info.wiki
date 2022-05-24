Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpellTarget& spellTarget, ProjectM.Buff& buff)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .

		        ProjectM.ControlledBy item2 = .Item

		        Unity.Entities.Entity entity = this.CreateEntity()

		        ProjectM.PrefabGUID item3 = .Item

		        this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UseBloodAltarSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UseBloodAltarSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UseBloodAltarSystem componentSystem, ProjectM.UseBloodAltarSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UseBloodAltarSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ControlledBy_0 = constant14
		this._ComponentDataFromEntity_ControlledBy_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Pylonstation_1 = constant18
		this._ComponentDataFromEntity_Pylonstation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_2 = constant20
		this._ComponentDataFromEntity_PrefabGUID_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B10$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UseBloodAltarSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


