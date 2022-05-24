Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Behaviours.RegisterEntityInBlackboard& registerEntityInBlackboard)

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		..ctor()

		local3.WriteRegister<Unity.Entities.Entity>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.RegisterEntityInBlackboardSystem/<>c__DisplayClass1_0& displayClass)
		  = displayClass.
		this.getBlackboardBuffer = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Behaviours.RegisterEntityInBlackboardSystem/<>c__DisplayClass1_0& displayClass)
		  = this.
		displayClass.getBlackboardBuffer = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Behaviours.RegisterEntityInBlackboard registerEntityInBlackboard = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.RegisterEntityInBlackboardSystem componentSystem, ProjectM.Behaviours.RegisterEntityInBlackboardSystem/<>c__DisplayClass1_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Behaviours.RunWithoutJobSystem_0000069D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.RegisterEntityInBlackboardSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


