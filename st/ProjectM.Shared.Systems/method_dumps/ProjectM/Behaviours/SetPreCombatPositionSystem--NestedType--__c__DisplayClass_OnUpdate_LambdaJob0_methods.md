Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.AggroConsumer& aggroConsumer, ProjectM.Behaviours.BehaviourTreeState& state, Unity.Transforms.Translation& translation)

		if (constant1 != 8)

		    if (constant1 != 0x40000)
		          = translation.
		        aggroConsumer.PreCombatPosition.z = constant1
		        return
		    endif
            
		    System.Single single = aggroConsumer.PreCombatPosition.z
		    aggroConsumer.PreCombatPosition.z = single
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = this.PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = this.PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = this.PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AggroConsumer aggroConsumer = runtimes.For(local5) //(Int32 i)

		    ProjectM.Behaviours.BehaviourTreeState behaviourTreeState = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(aggroConsumer, behaviourTreeState, translation) //(AggroConsumer& aggroConsumer, BehaviourTreeState& state, Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.SetPreCombatPositionSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(SetPreCombatPositionSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Behaviours.RunWithoutJobSystem_0000006E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.SetPreCombatPositionSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


