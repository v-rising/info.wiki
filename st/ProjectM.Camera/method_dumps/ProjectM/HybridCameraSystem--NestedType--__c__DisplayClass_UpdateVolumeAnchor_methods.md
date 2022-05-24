Type: <>c__DisplayClass_UpdateVolumeAnchor


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	System.Void OriginalLambdaBody(ProjectM.HybridCamera hybridCamera, ProjectM.CameraTarget& cameraTarget)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    .set_position()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	System.Void ReadFromDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	System.Void WriteToDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_ISharedComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn()

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CameraTarget cameraTarget = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	System.Void ScheduleTimeInitialize(ProjectM.HybridCameraSystem componentSystem, ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant19
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor <>c__DisplayClass_UpdateVolumeAnchor = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor>()
		return


