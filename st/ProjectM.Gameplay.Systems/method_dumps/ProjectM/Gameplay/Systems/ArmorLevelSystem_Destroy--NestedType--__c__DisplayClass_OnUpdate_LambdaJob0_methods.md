Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.ArmorLevel& armorLevel, ProjectM.Buff& buff)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)
		        ProjectM.ModificationId modificationId = armorLevel.ModificationId
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		        System.Int32 local10 = modificationId.Id

		        System.Boolean boolean3 = .RemoveModification()
		        ulong local13 = 0
		        armorLevel.ModificationId = local13
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getArmorLevelModifications = displayClass.getArmorLevelModifications
		  = displayClass.
		this.getArmorLevelModifications = getArmorLevelModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getArmorLevelModifications = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ArmorLevel armorLevel = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy componentSystem, ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ArmorLevelSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Equipment>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Equipment_0 = constant9
		this._ComponentDataFromEntity_Equipment_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000010B9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.ArmorLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


