Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CameraUser& cameraUser)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    this.cameraPos.z = 0

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    System.Single single = mousePosition.z

		    UnityEngine.Vector3 mousePosition2 = UnityEngine.Input.mousePosition
		    System.Single single2 = mousePosition2.z

		    Unity.Mathematics.float3 float3 = .ScreenToWorldPoint()
		    this.hasCamera = True
		    System.Single single3 = float3.z
		    this.mouseWorldPos.z = single3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0& displayClass)
		System.Single single = displayClass.cameraPos.z
		  = displayClass.
		this.hybridCameraDatas = constant1
		this.cameraPos.z = single
		System.Single single2 = displayClass.mouseWorldPos.z
		this.mouseWorldPos.z = single2
		System.Boolean hasCamera = displayClass.hasCamera
		this.hasCamera = hasCamera
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0& displayClass)
		System.Single single = this.cameraPos.z
		  = this.
		displayClass.hybridCameraDatas = constant1
		displayClass.cameraPos.z = single
		System.Single single2 = this.mouseWorldPos.z
		displayClass.mouseWorldPos.z = single2
		System.Boolean hasCamera = this.hasCamera
		displayClass.hasCamera = hasCamera
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CameraUser cameraUser = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Physics.PickingSystem componentSystem, ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PickingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Physics.RunWithoutJobSystem_00002355$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


