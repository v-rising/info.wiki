Type: CheckOnScreenSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckOnScreenSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._EntityQuery = constant17
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckOnScreenSystem
	System.Void OnUpdate()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CheckOnScreen> componentTypeHandle = .GetComponentTypeHandle<ProjectM.CheckOnScreen>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Hideable> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Hideable>()

		ProjectM.HybridCameraData singleton = .GetSingleton<ProjectM.HybridCameraData>()
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		Unity.Entities.EntityQuery _EntityQuery = this._EntityQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CheckOnScreenSystem/CheckOnScreenJob>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckOnScreenSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckOnScreenSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_0 = constant12
		return
		throw new System.NullReferenceException()


