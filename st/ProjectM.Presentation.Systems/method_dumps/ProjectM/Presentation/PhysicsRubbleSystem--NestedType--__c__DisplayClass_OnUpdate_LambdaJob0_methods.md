Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Physics.PhysicsRubble& physicsRubble)
		physicsRubble.Age = constant4

		if (physicsRubble.SpawnedSequence == False)
		    System.Single duration = physicsRubble.Duration

		    [instruction error - managed method being called is null]

		    if ( != 0)

		        .Add()
		    endif
            
		    physicsRubble.SpawnedSequence = True
		endif
        

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.PhysicsRubbleSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newSequences = displayClass.newSequences
		this.deltaTime = constant1
		this.newSequences = newSequences
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToDestroy = displayClass.entitiesToDestroy
		this.entitiesToDestroy = entitiesToDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.PhysicsRubbleSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newSequences = this.newSequences
		displayClass.deltaTime = constant1
		displayClass.newSequences = newSequences
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToDestroy = this.entitiesToDestroy
		displayClass.entitiesToDestroy = entitiesToDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Physics.PhysicsRubble physicsRubble = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.PhysicsRubbleSystem componentSystem, ProjectM.Presentation.PhysicsRubbleSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_000001F7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


