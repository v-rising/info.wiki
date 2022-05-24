Type: <>c__DisplayClass_UpdateCameraData


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData
	System.Void OriginalLambdaBody(ProjectM.HybridCamera camera, Unity.Entities.DynamicBuffer`1<ProjectM.HybridCameraFrustumPlanes> hybridCameraFrustumPlanes, ProjectM.HybridCameraData& cameraData)

		UnityEngine.Camera component = .GetComponent<UnityEngine.Camera>()

		System.Int32 pixelWidth = component.pixelWidth

		System.Int32 pixelHeight = component.pixelHeight

		System.Single fieldOfView = component.fieldOfView

		System.Single nearClipPlane = component.nearClipPlane

		System.Single farClipPlane = component.farClipPlane
		ulong local15 = 0

		Viewport viewport = Viewport.CalculatePerspectiveViewport()
		System.Single single = viewport.ProjectionMatrix.c3.w
		System.Single nearClipPlane2 = viewport.NearClipPlane
		  = viewport.
		System.Single single2 = viewport.ProjectionMatrix.c1.y
		System.Single single3 = viewport.ProjectionMatrix.c2.y
		cameraData.Viewport = constant14
		cameraData. = nearClipPlane2
		cameraData. = nearClipPlane
		cameraData. = single2
		cameraData. = single3
		cameraData. = single

		UnityEngine.Transform transform = .transform

		UnityEngine.Quaternion rotation = .rotation
		cameraData.Rotation = constant20

		UnityEngine.Transform transform2 = .transform

		UnityEngine.Vector3 position = .position
		System.Single single4 = position.z

		[instruction error - managed method being called is null]
		  = single4.
		cameraData.Position.z = single4

		UnityEngine.Transform transform3 = .transform

		UnityEngine.Vector3 position2 = .position
		System.Single single5 = position2.z

		[instruction error - managed method being called is null]
		  = single5.

		UnityEngine.Transform transform4 = .transform

		UnityEngine.Quaternion rotation2 = .rotation

		[instruction error - managed method being called is null]

		Unity.Mathematics.float4x4 float4x4 = CameraMath.CreateViewMatrix()
		cameraData.ViewMatrix = constant42
		Unity.Mathematics.float4 float4 = float4x4.c1
		cameraData.ViewMatrix.c1 = float4
		Unity.Mathematics.float4 float42 = float4x4.c2
		cameraData.ViewMatrix.c2 = float42
		Unity.Mathematics.float4 float43 = float4x4.c3
		cameraData.ViewMatrix.c3 = float43
		UnityEngine.Vector4[] _FrustrumPlanes = ProjectM.HybridCameraSystem._FrustrumPlanes

		ProjectM.HybridCameraSystem.ConstructFrustumPlanes(component, _FrustrumPlanes) //(Camera camera, Vector4[] planeNormals)
		UnityEngine.Vector4[] _FrustrumPlanes2 = ProjectM.HybridCameraSystem._FrustrumPlanes
		local15 += 2
		local15 += local15

		[instruction error - managed method being called is null]

		hybridCameraFrustumPlanes.set_Item()
		local15 += 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.HybridCameraFrustumPlanes> runtime_hybridCameraFrustumPlanes = runtimes.runtime_hybridCameraFrustumPlanes
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.HybridCameraData hybridCameraData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData
	System.Void ScheduleTimeInitialize(ProjectM.HybridCameraSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(HybridCameraSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData <>c__DisplayClass_UpdateCameraData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData>()
		return


