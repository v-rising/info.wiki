Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.AggroConsumer& aggroConsumer, Unity.Transforms.Translation& translation)
		  = translation.
		aggroConsumer.PreCombatPosition.z = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = this.PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = this.PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AggroConsumer aggroConsumer = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(aggroConsumer, translation) //(AggroConsumer& aggroConsumer, Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn componentSystem)
		ulong local2 = 0

		this.ScheduleTimeInitialize(componentSystem, local2) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Behaviours.RunWithoutJobSystem_00000060$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.SetPreCombatPositionSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


