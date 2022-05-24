Type: <>c__DisplayClass_UpdatePlaybackCamera


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	System.Void OriginalLambdaBody(ProjectM.HybridCamera camera, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		  = this.
		  = this.
		  = this.

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		ulong local7 = 0

		UnityEngine.Transform transform = .transform

		[instruction error - managed method being called is null]
		ulong local10 = 0
		  = transform.

		[instruction error - managed method being called is null]

		transform.SetPositionAndRotation(local7, local10) //(Vector3 position, Quaternion rotation)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	System.Void ReadFromDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_1& displayClass)
		  = displayClass.
		System.Single screenShakeScale = displayClass.CS$<>8__locals1.screenShakeScale
		this.singleton = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	System.Void WriteToDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_1& displayClass)
		System.Single single = this.additive.z
		  = this.
		displayClass.singleton = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		displayClass.CS$<>8__locals1.additive.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	System.Void ScheduleTimeInitialize(ProjectM.HybridCameraSystem componentSystem, ProjectM.HybridCameraSystem/<>c__DisplayClass4_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HybridCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera <>c__DisplayClass_UpdatePlaybackCamera = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera>()
		return


