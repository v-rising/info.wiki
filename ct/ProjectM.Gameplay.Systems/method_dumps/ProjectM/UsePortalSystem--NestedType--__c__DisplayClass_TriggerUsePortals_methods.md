Type: <>c__DisplayClass_TriggerUsePortals


	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UsePortal& usePortal, ProjectM.SpellTarget& interactTarget, ProjectM.EntityOwner& entityOwner)
		ulong local5 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        UnityEngine.Debug.LogError("Invalid UsePortal request. InteractTarget was not of a supported type!") //(Object message)
		    else
		    else
		    endif
            
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity entity = this.CreateEntity()

		    this.AddComponent<ProjectM.TeleportationRequest>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	System.Void ReadFromDisplayClass(ProjectM.UsePortalSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		this.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	System.Void WriteToDisplayClass(ProjectM.UsePortalSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.entityCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_interactTarget = runtimes.runtime_interactTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UsePortal usePortal = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	System.Void ScheduleTimeInitialize(ProjectM.UsePortalSystem componentSystem, ProjectM.UsePortalSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UsePortalSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkPortal> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ChunkPortal>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ChunkPortal_0 = constant13
		this._ComponentDataFromEntity_ChunkPortal_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ChunkWaypoint>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ChunkWaypoint_1 = constant15
		this._ComponentDataFromEntity_ChunkWaypoint_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals/ProjectM.RunWithoutJobSystem_00000E75$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals <>c__DisplayClass_TriggerUsePortals = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UsePortalSystem/ProjectM.<>c__DisplayClass_TriggerUsePortals>()
		return


