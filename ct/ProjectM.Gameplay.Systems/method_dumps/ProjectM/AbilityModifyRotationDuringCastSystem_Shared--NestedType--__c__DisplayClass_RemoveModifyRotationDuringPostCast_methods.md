Type: <>c__DisplayClass_RemoveModifyRotationDuringPostCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityPostCastEndedEvent& abilityPostCastEnded)
		Unity.Entities.Entity ability = abilityPostCastEnded.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)

		        .DestroyEntity()
		        ulong local22 = 0

		        [instruction error - managed method being called is null]

		        .SetComponent<ProjectM.ModifyRotationDuringCast>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityPostCastEndedEvent abilityPostCastEndedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyRotationDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyRotationDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ModifyRotationDuringCast> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ModifyRotationDuringCast>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ModifyRotationDuringCast_0 = constant10
		this._ComponentDataFromEntity_ModifyRotationDuringCast_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast <>c__DisplayClass_RemoveModifyRotationDuringPostCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast>()
		return


