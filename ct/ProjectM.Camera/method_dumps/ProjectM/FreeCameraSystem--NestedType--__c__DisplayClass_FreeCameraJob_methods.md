Type: <>c__DisplayClass_FreeCameraJob


	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.FreeCameraState& cameraState, Unity.Transforms.Rotation& rotation, ProjectM.Audio.StudioListener& listener, ProjectM.CameraTarget& cameraTarget, ProjectM.FreeCamera& freeCamera)

		this.Execute()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	System.Void ReadFromDisplayClass(ProjectM.FreeCameraSystem/<>c__DisplayClass10_0& displayClass)
		  = displayClass.
		this.job = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	System.Void WriteToDisplayClass(ProjectM.FreeCameraSystem/<>c__DisplayClass10_0& displayClass)
		  = this.
		displayClass.job = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CameraTarget> runtime_cameraTarget = runtimes.runtime_cameraTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.FreeCameraState freeCameraState = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Audio.StudioListener studioListener = .For(local5) //(Int32 i)

		    ProjectM.CameraTarget cameraTarget = .For(local5) //(Int32 i)

		    ProjectM.FreeCamera freeCamera = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	System.Void ScheduleTimeInitialize(ProjectM.FreeCameraSystem componentSystem, ProjectM.FreeCameraSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FreeCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob/ProjectM.RunWithoutJobSystem_0000001D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob <>c__DisplayClass_FreeCameraJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob>()
		return


