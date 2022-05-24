Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Equippable& equippable)

		System.Boolean boolean = equippable.TryGetSyncedEntity()

		if (boolean != False)
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        this.AddComponent<ProjectM.Equipped>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.EquipmentSystem_Client/<>c__DisplayClass0_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.EquipmentSystem_Client/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Equippable equippable = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.EquipmentSystem_Client componentSystem, ProjectM.EquipmentSystem_Client/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EquipmentSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000CBF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EquipmentSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


