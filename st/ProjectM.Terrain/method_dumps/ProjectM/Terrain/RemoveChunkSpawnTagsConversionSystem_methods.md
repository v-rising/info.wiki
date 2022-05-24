Type: RemoveChunkSpawnTagsConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem
	System.Void OnUpdate()
		ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		UnityEngine.GameObject terrain = existingSystem.Terrain
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(terrain, local10) //(Object x, Object y)

		if (boolean != False)
		    System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		    hashSet..ctor()
		    enumeratorInstance.names = hashSet

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.PrefabGuidComponent>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RemoveChunkSpawnTagsConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


