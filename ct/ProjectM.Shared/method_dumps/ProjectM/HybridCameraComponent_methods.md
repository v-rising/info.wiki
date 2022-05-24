Type: HybridCameraComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.HybridCameraData>(entity) //(Entity entity)

		System.Boolean boolean2 = .AddComponent<ProjectM.CameraTarget>(entity) //(Entity entity)
		UnityEngine.Camera cameraPrefab = this.CameraPrefab

		UnityEngine.GameObject gameObject = cameraPrefab.gameObject

		System.Boolean boolean3 = cameraPrefab.AddSharedComponentData<ProjectM.HybridCamera>()

		Unity.Entities.DynamicBuffer`1<ProjectM.HybridCameraFrustumPlanes> dynamicBuffer = cameraPrefab.AddBuffer<ProjectM.HybridCameraFrustumPlanes>(entity) //(Entity entity)

		System.Int32 int32 = cameraPrefab.Add(entity) //(T elem)

		if (cameraPrefab == 0)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraComponent
	System.Void .ctor()

		base..ctor()
		return


