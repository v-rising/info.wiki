Type: <>c__DisplayClass_AddScreenShakes


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ScreenShake& shakeData, ProjectM.Age& age, ProjectM.LifeTime& lifeTime)
		System.Single forwardForce = shakeData.ForwardForce
		System.Single sideForce = shakeData.SideForce

		System.Single single = UnityEngine.Mathf.Max(forwardForce, sideForce) //(Single a, Single b)
		sideForce = single

		System.Single single2 = .Evaluate(sideForce) //(Single t)

		System.Single single3 = .Evaluate()
		System.Single sideForce2 = shakeData.SideForce

		System.Single single4 = .Evaluate()

		System.Single single5 = .Evaluate()
		System.Single local19 = single5 * shakeData.ForwardForce
		System.Single single6 = this.additive.z

		if (constant9 != 0xFFFFFFFD)
		    Unity.Mathematics.quaternion cameraRotation = this.cameraRotation

		    [instruction error - managed method being called is null]
		      = local19.

		    [instruction error - managed method being called is null]
		      = local19.
		else
		    System.Single single7 = shakeData.Direction.z

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single8 = vector3.z

		    [instruction error - managed method being called is null]
		      = single8.
		endif
        
		this.additive.z = single6

		.DestroyEntity(entity) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	System.Void ReadFromDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		System.Single screenShakeScale = displayClass.screenShakeScale
		Unity.Mathematics.quaternion cameraRotation = displayClass.cameraRotation
		this.screenShakeScale = screenShakeScale
		System.Single single = displayClass.additive.z
		this.cameraRotation = cameraRotation
		this.additive.z = single
		Unity.Entities.EntityCommandBuffer buffer = displayClass.buffer
		this.buffer = buffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	System.Void WriteToDisplayClass(ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Mathematics.quaternion cameraRotation = this.cameraRotation
		displayClass.screenShakeScale = constant1
		System.Single single = this.additive.z
		displayClass.cameraRotation = cameraRotation
		displayClass.additive.z = single
		Unity.Entities.EntityCommandBuffer buffer = this.buffer
		displayClass.buffer = buffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Age> runtime_age = runtimes.runtime_age
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ScreenShake screenShake = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	System.Void ScheduleTimeInitialize(ProjectM.HybridCameraSystem componentSystem, ProjectM.HybridCameraSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HybridCameraSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes <>c__DisplayClass_AddScreenShakes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes>()
		return


