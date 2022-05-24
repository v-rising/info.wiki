Type: <>c__DisplayClass_DisableOrEnableEntities


	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	System.Void OriginalLambdaBody(ProjectM.ToggleDisabledEvent& disableEnableEvent)
		ulong local2 = 0
		Unity.Entities.Entity entity = disableEnableEvent.Entity

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		if (boolean != False)
		    System.Boolean wasDisabled = disableEnableEvent.WasDisabled

		    if (constant8 == 0)

		        if (wasDisabled == False)

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		            Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()

		            ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		            .RemoveComponent(entity, local2) //(Entity e, ComponentTypes componentTypes)
		        else

		            Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WasDisabledBeforeNoPlayersInRange>()

		            Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()

		            ..ctor(componentType3, componentType4) //(ComponentType a, ComponentType b)

		            .RemoveComponent()
		        else

		            if (wasDisabled == False)

		                Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		                Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()

		                ..ctor(componentType5, componentType6) //(ComponentType a, ComponentType b)
		            else

		                Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WasDisabledBeforeNoPlayersInRange>()

		                Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()

		                ..ctor(componentType7, componentType8) //(ComponentType a, ComponentType b)
		            endif
                    

		            .AddComponent()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	System.Void ReadFromDisplayClass(ProjectM.ActuallyDisableSystem/<>c__DisplayClass1_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.entityManager = constant1
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	System.Void WriteToDisplayClass(ProjectM.ActuallyDisableSystem/<>c__DisplayClass1_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.entityManager = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ToggleDisabledEvent toggleDisabledEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	System.Void ScheduleTimeInitialize(ProjectM.ActuallyDisableSystem componentSystem, ProjectM.ActuallyDisableSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ActuallyDisableSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities/ProjectM.RunWithoutJobSystem_0000152C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities <>c__DisplayClass_DisableOrEnableEntities = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ActuallyDisableSystem/ProjectM.<>c__DisplayClass_DisableOrEnableEntities>()
		return


