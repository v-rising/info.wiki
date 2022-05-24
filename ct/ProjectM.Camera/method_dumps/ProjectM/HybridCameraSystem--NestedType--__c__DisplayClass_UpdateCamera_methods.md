Type: <>c__DisplayClass_UpdateCamera


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	System.Void OriginalLambdaBody(ProjectM.HybridCamera camera, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		  = translation.
		  = this.

		UnityEngine.Transform transform = .transform

		[instruction error - managed method being called is null]
		  = transform.

		[instruction error - managed method being called is null]

		transform.SetPositionAndRotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	System.Void ReadFromDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		System.Single single = displayClass.additive.z
		this. = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	System.Void WriteToDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.additive.z = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	System.Void ScheduleTimeInitialize(ProjectM.HybridCameraSystem componentSystem, ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HybridCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera <>c__DisplayClass_UpdateCamera = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera>()
		return


