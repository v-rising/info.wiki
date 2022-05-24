Type: <>c__DisplayClass_DisableHeightCorrectionDuringCast_Start


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability
		ulong local3 = 0

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)
		    ulong local5 = 0

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        Unity.Entities.Entity abilityGroup = castStartedEvent.AbilityGroup
		        ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		        Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences

		        ProjectM.ModificationId modificationId = .ApplyModification()
		        System.Int32 local18 = modificationId.Id

		        .set_Item()
		    endif
            
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    .AssertEntitySpawnedWithinECB(ability2) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	System.Void ReadFromDisplayClass(ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	System.Void WriteToDisplayClass(ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getBoolModifications = constant1
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	System.Void ScheduleTimeInitialize(ProjectM.AbilityDisableHeightCorrectionSystem_Shared componentSystem, ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityDisableHeightCorrectionSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DisableHeightCorrectionDuringCast> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DisableHeightCorrectionDuringCast>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DisableHeightCorrectionDuringCast_0 = constant12
		this._ComponentDataFromEntity_DisableHeightCorrectionDuringCast_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Height> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Height>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Height_1 = constant14
		this._ComponentDataFromEntity_Height_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start/ProjectM.RunWithoutJobSystem_000001DB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start <>c__DisplayClass_DisableHeightCorrectionDuringCast_Start = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start>()
		return


