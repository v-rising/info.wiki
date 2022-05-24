Type: HybridModelTransformComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelTransformComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)
		UnityEngine.Transform transform = this.Transform
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local7) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String name = gameObject.name

		    System.String string = System.String.Concat("Transform is null in HybridModelTransformComponent on ", name) //(String str0, String str1)

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		    return
		endif
        

		Unity.Entities.EntityManager entityManager = world.EntityManager
		ulong local20 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Hybrid.HybridModelTransformData>(hybridEntity, local20) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager2 = world.EntityManager
		UnityEngine.Transform transform2 = this.Transform

		.AddComponentObject(hybridEntity, transform2) //(Entity entity, Object componentData)

		if (this.IsPlayer != False)

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager
		    ulong local28 = 0

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Hybrid.HybridModelPlayerTransformData>(hybridEntity, local28) //(Entity entity, T componentData)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelTransformComponent
	System.Boolean HasContentErrors()
		UnityEngine.Transform transform = this.Transform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("Transform is null in HybridModelTransformComponent on ", name) //(String str0, String str1)

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelTransformComponent
	System.Void Reset()

		UnityEngine.Transform transform = base.transform
		this.Transform = transform



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelTransformComponent
	System.Void .ctor()

		base..ctor()
		return


