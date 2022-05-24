Type: <>c__DisplayClass_OrbitCameraJob


	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.OrbitCameraState& state, Unity.Transforms.Rotation& rotation, ProjectM.Audio.StudioListener& listener, ProjectM.CameraTarget& cameraTarget, ProjectM.OrbitCamera& orbitCamera)

		this.Execute()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	System.Void ReadFromDisplayClass(ProjectM.OrbitCameraSystem/<>c__DisplayClass7_0& displayClass)
		  = displayClass.
		this.job = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	System.Void WriteToDisplayClass(ProjectM.OrbitCameraSystem/<>c__DisplayClass7_0& displayClass)
		  = this.
		displayClass.job = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CameraTarget> runtime_cameraTarget = runtimes.runtime_cameraTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.OrbitCameraState orbitCameraState = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Audio.StudioListener studioListener = .For(local5) //(Int32 i)

		    ProjectM.CameraTarget cameraTarget = .For(local5) //(Int32 i)

		    ProjectM.OrbitCamera orbitCamera = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	System.Void ScheduleTimeInitialize(ProjectM.OrbitCameraSystem componentSystem, ProjectM.OrbitCameraSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(OrbitCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob/ProjectM.RunWithoutJobSystem_000000A2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob <>c__DisplayClass_OrbitCameraJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob>()
		return


