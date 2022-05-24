Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.JumpFromCliffs& jumpFromCliffs)
		System.Boolean isNearbyLowerPosition = this.isNearbyLowerPosition
		jumpFromCliffs.AllowJump._Value = isNearbyLowerPosition
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean shouldBeAbleToJumpDown = displayClass.shouldBeAbleToJumpDown
		this.shouldBeAbleToJumpDown = shouldBeAbleToJumpDown
		System.Boolean isNearbyLowerPosition = displayClass.isNearbyLowerPosition
		this.isNearbyLowerPosition = isNearbyLowerPosition
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.shouldBeAbleToJumpDown = constant1
		System.Boolean isNearbyLowerPosition = this.isNearbyLowerPosition
		displayClass.isNearbyLowerPosition = isNearbyLowerPosition
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.JumpFromCliffs jumpFromCliffs = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.JumpFromCliffsHUDCheckSystem componentSystem, ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000000A6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


