Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.SpellLevel& spellLevel, ProjectM.Buff& buff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
		        ProjectM.ModificationId modificationId = spellLevel.ModificationId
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
		        spellLevel.ModificationId = local13
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getEquipmentLevel = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> floatModifications = displayClass.floatModifications
		this. = 
		  = displayClass.
		this.floatModifications = floatModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getEquipmentLevel = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> floatModifications = this.floatModifications
		displayClass. = 
		  = this.
		displayClass.floatModifications = floatModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpellLevel spellLevel = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy componentSystem, ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpellLevelSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000165B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.SpellLevelSystem_Destroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


