Type: DoubleFrameDebugSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DoubleFrameDebugSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DoubleFrameDebugSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DoubleFrameDebugSystem
	System.Void OnUpdate()

		ProjectM.WorldFrame singleton = .GetSingleton()
		System.Int32 local2 = singleton.Frame

		if (this._LastFrameCount == singleton)

		    UnityEngine.Debug.LogError("Frame didn't change between two updates. This is not allowed and will cause crashes!") //(Object message)
		endif
        
		this._LastFrameCount = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DoubleFrameDebugSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DoubleFrameDebugSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


