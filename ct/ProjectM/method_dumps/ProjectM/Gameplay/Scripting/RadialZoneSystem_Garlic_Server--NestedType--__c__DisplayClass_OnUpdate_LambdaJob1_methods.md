Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared& garlicDebuff, ProjectM.Buff& buff)
		ulong local4 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_181A394D1
            endif
		    local4 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return

		INSN_181A394D1:

		this.RemoveAtSwapBack()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> charactersInArea = displayClass.charactersInArea
		this.charactersInArea = charactersInArea
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/<>c__DisplayClass5_0& displayClass)
		displayClass.charactersInArea = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared script_GarlicAreaDebuff_DataShared = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server componentSystem, ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RadialZoneSystem_Garlic_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Gameplay.Scripting.RunWithoutJobSystem_00002D72$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


