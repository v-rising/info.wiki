Type: <>c__DisplayClass_UpdateCameraInputs


	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	System.Void OriginalLambdaBody(ProjectM.TopdownCameraState& cameraState, ProjectM.TopdownCamera& cameraData)
		System.Boolean freezeMouseInputs = this.freezeMouseInputs

		.UpdateCameraInputs(cameraData, freezeMouseInputs, cameraState) //(TopdownCamera& cameraData, Boolean freezeMouseInputs, TopdownCameraState& cameraState)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	System.Void ReadFromDisplayClass(ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0& displayClass)
		this.<>4__this = constant1
		System.Boolean freezeMouseInputs = displayClass.freezeMouseInputs
		this.freezeMouseInputs = freezeMouseInputs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	System.Void WriteToDisplayClass(ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0& displayClass)
		displayClass.<>4__this = constant1
		System.Boolean freezeMouseInputs = this.freezeMouseInputs
		displayClass.freezeMouseInputs = freezeMouseInputs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TopdownCameraState topdownCameraState = runtimes.For(local5) //(Int32 i)

		    ProjectM.TopdownCamera topdownCamera = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(topdownCameraState, topdownCamera) //(TopdownCameraState& cameraState, TopdownCamera& cameraData)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	System.Void ScheduleTimeInitialize(ProjectM.TopdownCameraSystem componentSystem, ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs <>c__DisplayClass_UpdateCameraInputs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs>()
		return


