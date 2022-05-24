Type: DestroyDisabledChildrenConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDisabledChildrenConversionSystem
	System.Void OnUpdate()
		ProjectM.DestroyDisabledChildrenConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.DestroyDisabledChildrenConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()
		System.Int64 local9 = 1024

		list..ctor(local9) //(Int32 capacity)
		enumeratorInstance.transformsToDestroy = list

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<UnityEngine.Transform>()
		ulong local22 = 0
		System.Int32 32 = 32
		  = enumeratorInstance.

		if (local22 < entities)
		    ulong local23 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren()
		    local22 += 1
		     += 8
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDisabledChildrenConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDisabledChildrenConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


