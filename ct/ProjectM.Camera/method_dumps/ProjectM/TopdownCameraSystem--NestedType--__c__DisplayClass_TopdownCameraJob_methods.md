Type: <>c__DisplayClass_TopdownCameraJob


	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TopdownCameraState& state, ProjectM.Audio.StudioListener& studioListener, Unity.Transforms.Rotation& rotation, ProjectM.CameraTarget& cameraTarget, ProjectM.TopdownCamera& topdownCamera)

		this.Execute()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	System.Void ReadFromDisplayClass(ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0& displayClass)
		System.Int64 local2 = 2
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this.job = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	System.Void WriteToDisplayClass(ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0& displayClass)
		  = this.
		displayClass.job = constant2
		  = this.
		displayClass.job = 
		  = this.
		displayClass.job = constant2
		  = this.
		displayClass.job = 
		  = this.
		displayClass.job = constant2
		  = this.
		displayClass.job = 
		  = this.
		displayClass.job = constant2
		displayClass.job = 
		displayClass.job = constant3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Audio.StudioListener> runtime_studioListener = runtimes.runtime_studioListener
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CameraTarget> runtime_cameraTarget = runtimes.runtime_cameraTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TopdownCameraState topdownCameraState = .For(local5) //(Int32 i)

		    ProjectM.Audio.StudioListener studioListener = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.CameraTarget cameraTarget = .For(local5) //(Int32 i)

		    ProjectM.TopdownCamera topdownCamera = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	System.Void ScheduleTimeInitialize(ProjectM.TopdownCameraSystem componentSystem, ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TopdownCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob/ProjectM.RunWithoutJobSystem_000000CD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob <>c__DisplayClass_TopdownCameraJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob>()
		return


