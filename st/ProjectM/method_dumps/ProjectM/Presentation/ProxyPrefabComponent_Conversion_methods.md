Type: ProxyPrefabComponent_Conversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent_Conversion
	System.Void OnUpdate()
		ProjectM.Presentation.ProxyPrefabComponent_Conversion/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Presentation.ProxyPrefabComponent_Conversion/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		enumeratorInstance.gameObjectLookup = existingSystem
		ProjectM.GameObjectLookupConversionSystem gameObjectLookup = enumeratorInstance.gameObjectLookup
		UnityEngine.GameObject terrain = gameObjectLookup.Terrain
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(terrain, local11) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.Presentation.ProxyPrefabComponent>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent_Conversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent_Conversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


