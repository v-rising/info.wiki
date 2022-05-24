Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Dash& dash, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifeTime)
		  = dash.
		  = .

		.AddCurve()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.DashSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.AddMovementCurveEntry movementCurves = displayClass.movementCurves
		Unity.Collections.NativeArray`1<System.Int32> nativeArray = displayClass.movementCurves.Id
		this.currentTime = constant1
		this.movementCurves = movementCurves
		this.movementCurves.Id = nativeArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.DashSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.AddMovementCurveEntry movementCurves = this.movementCurves
		Unity.Collections.NativeArray`1<System.Int32> nativeArray = this.movementCurves.Id
		displayClass.currentTime = constant1
		displayClass.movementCurves = movementCurves
		displayClass.movementCurves.Id = nativeArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Dash dash = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.DashSystem componentSystem, ProjectM.Gameplay.DashSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DashSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.RunWithoutJobSystem_00000FAB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


