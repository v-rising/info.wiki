Type: AnimationStateComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationStateComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.AnimationStateBuffer> dynamicBuffer = .AddBuffer<ProjectM.AnimationStateBuffer>()

		.ResizeUninitialized(4) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.AnimationStateBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationStateComponent
	System.Void .ctor()

		base..ctor()
		return


