Type: <>c__DisplayClass_NewCamera


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.HybridCamera camera)
		ulong local3 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(main, local6) //(Object x, Object y)

		if (boolean != False)
		    ulong local8 = 0

		    UnityEngine.Camera main2 = UnityEngine.Camera.main

		    UnityEngine.GameObject gameObject = main2.gameObject
		    ulong local13 = 0

		    gameObject.SetActive(local13) //(Boolean value)
		endif
        

		UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>()
		camera.Camera = gameObject2
		UnityEngine.GameObject gameObject3 = new UnityEngine.GameObject()

		gameObject3..ctor("CameraVolumeAnchor") //(String name)

		UnityEngine.Transform transform = gameObject3.transform

		UnityEngine.Transform transform2 = .transform

		transform.parentInternal = transform2

		UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = .GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()

		UnityEngine.Transform transform3 = gameObject3.transform
		component.volumeAnchorOverride = transform3

		UnityEngine.Transform transform4 = gameObject3.transform
		camera.VolumeAnchor = transform4

		this.SetSharedComponent<ProjectM.HybridCamera>()

		this.AddComponent<ProjectM.HybridCameraInstancedTag>(entity) //(Entity e)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	System.Void ReadFromDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	System.Void WriteToDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_ISharedComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)
		    Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_ISharedComponentData`1/Runtime<ProjectM.HybridCamera> runtime_camera = runtimes.runtime_camera

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	System.Void ScheduleTimeInitialize(ProjectM.HybridCameraSystem componentSystem, ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera <>c__DisplayClass_NewCamera = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera>()
		return


