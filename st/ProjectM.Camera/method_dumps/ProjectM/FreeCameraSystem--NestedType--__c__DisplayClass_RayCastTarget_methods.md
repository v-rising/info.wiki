Type: <>c__DisplayClass_RayCastTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CameraTarget& cameraTarget, ProjectM.FreeCamera& freeCamera, Unity.Transforms.Rotation& rotation)

		T item = .Item
		  = .

		[instruction error - managed method being called is null]
		  = .

		Unity.Mathematics.float3 forward = quaternionextensions.GetForward()
		System.Single single = forward.z

		[instruction error - managed method being called is null]
		  = single.

		..ctor()

		[instruction error - managed method being called is null]
		  = single.

		..ctor()

		System.Boolean boolean = .Raycast()

		if (boolean != False)

		    UnityEngine.Vector3 point = .GetPoint(1) //(Single distance)
		    ulong local21 = 0
		    System.Single single2 = point.z

		    [instruction error - managed method being called is null]
		    Unity.Entities.Entity bonusCustomTargetEntity = freeCamera.BonusCustomTargetEntity
		      = single2.

		    this.set_Item(bonusCustomTargetEntity, local21) //(Entity entity, T value)
		    Unity.Entities.Entity bonusCustomTargetEntity2 = freeCamera.BonusCustomTargetEntity
		    cameraTarget.Target = bonusCustomTargetEntity2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	System.Void ReadFromDisplayClass(ProjectM.FreeCameraSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> translationAccessor = displayClass.translationAccessor
		Unity.Entities.LookupCache m_Cache = displayClass.translationAccessor.m_Cache
		this.translationAccessor = translationAccessor
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	System.Void WriteToDisplayClass(ProjectM.FreeCameraSystem/<>c__DisplayClass10_0& displayClass)
		  = this.
		displayClass.translationAccessor = constant1
		displayClass.translationAccessor.m_Cache = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.FreeCamera> runtime_freeCamera = runtimes.runtime_freeCamera
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CameraTarget cameraTarget = .For(local5) //(Int32 i)

		    ProjectM.FreeCamera freeCamera = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	System.Void ScheduleTimeInitialize(ProjectM.FreeCameraSystem componentSystem, ProjectM.FreeCameraSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FreeCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget <>c__DisplayClass_RayCastTarget = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget>()
		return


