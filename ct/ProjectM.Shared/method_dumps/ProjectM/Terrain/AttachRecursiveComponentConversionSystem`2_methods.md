Type: AttachRecursiveComponentConversionSystem`2


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveComponentConversionSystem`2
	System.Void OnCreate()

		base.OnCreate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveComponentConversionSystem`2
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

	Declaring Type: ProjectM.Terrain.AttachRecursiveComponentConversionSystem`2
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveComponentConversionSystem`2
	System.Void <OnUpdate>b__1_0(Unity.Entities.Entity entity, TAuthoring attachComponent)
		ulong local3 = 0

		UnityEngine.Transform transform = attachComponent.transform
		  = .

		ProjectM.Terrain.RecursiveComponentAttaching.AttachRecursiveComponent(this, transform, attachComponent) //(GameObjectConversionSystem conversionSystem, Transform transform, TComp valueToAttach)

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity()

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		System.Boolean boolean = .HasComponent(primaryEntity) //(Entity entity)

		if (boolean != False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    [instruction error - managed method being called is null]

		    if (componentType == 0)

		        Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager
		          = .

		        [instruction error - managed method being called is null]
		    endif
            
		    return
		endif
        

		Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager
		  = .

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.AttachRecursiveComponentConversionSystem`2
	System.Void OnCreateForCompiler()

		base..ctor()
		return
		throw new System.NullReferenceException()


