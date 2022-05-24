Type: AttachRecursiveSharedComponentConversionSystem`2


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveSharedComponentConversionSystem`2
	System.Void OnCreate()

		base.OnCreate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveSharedComponentConversionSystem`2
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor()

		.ForEach()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveSharedComponentConversionSystem`2
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveSharedComponentConversionSystem`2
	System.Void <OnUpdate>b__1_0(Unity.Entities.Entity entity, TAuthoring attachComponent)

		UnityEngine.Transform transform = attachComponent.transform
		  = .

		ProjectM.Terrain.RecursiveComponentAttaching.AttachRecursiveSharedComponent(this, transform, attachComponent) //(GameObjectConversionSystem conversionSystem, Transform transform, TComp valueToAttach)

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity()

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		System.Boolean boolean = .HasComponent(primaryEntity) //(Entity entity)

		Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		  = .

		if (boolean != False)

		    [instruction error - managed method being called is null]
		    return
		endif
        

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveSharedComponentConversionSystem`2
	System.Void OnCreateForCompiler()

		base..ctor()
		return
		throw new System.NullReferenceException()


