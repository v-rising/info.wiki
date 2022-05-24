Type: WorldZoneAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldZoneAuthoring
	ProjectM.Terrain.WorldZoneCollectionAuthoring GetZoneCollection()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Transform parent = transform.parent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(parent, local6) //(Object x, Object y)

		if (boolean != False)
		    ulong local8 = 0
		    return local8
		endif
        

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Transform parent2 = transform2.parent

		ProjectM.Terrain.WorldZoneCollectionAuthoring component = parent2.GetComponent<ProjectM.Terrain.WorldZoneCollectionAuthoring>()
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldZoneAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Component component)
		ProjectM.Terrain.MapMaker.MapMakerDefinition mapDefinition = this.MapDefinition

		if (mapDefinition != 0)
		endif
        
		ProjectM.Terrain.WorldZone zone = this.Zone

		[instruction error - managed method being called is null]

		System.Boolean boolean = conversionSystem.AddComponentData<ProjectM.Terrain.WorldZoneId>()
		ulong local15 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(mapDefinition, local15) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_182B2AA42
        endif

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("World Map Issue: Map texture was null for ", name, "! Is it not generated?") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)
		return

		INSN_182B2AA42:
		ProjectM.Terrain.ManagedWorldZoneData managedWorldZoneData = new ProjectM.Terrain.ManagedWorldZoneData()

		managedWorldZoneData..ctor()
		managedWorldZoneData.MapTexture = 0

		UnityEngine.Matrix4x4 matrix4x4 = ProjectM.Terrain.WorldZoneCollectionAuthoring.CalculateMapProjectionMatrix()

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		managedWorldZoneData.ProjectionMatrix = constant48
		Unity.Mathematics.float4 float4 = float4x4.c1
		managedWorldZoneData.ProjectionMatrix.c1 = float4
		Unity.Mathematics.float4 float42 = float4x4.c2
		managedWorldZoneData.ProjectionMatrix.c2 = float42
		Unity.Mathematics.float4 float43 = float4x4.c3
		managedWorldZoneData.ProjectionMatrix.c3 = float43

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Terrain.ManagedWorldZoneData>()
		Unity.Mathematics.float4x4 projectionMatrix = managedWorldZoneData.ProjectionMatrix

		System.Boolean boolean3 = .AddComponentData<ProjectM.Terrain.WorldZoneTextureProjectionMatrix>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.RevealedMap_Client> dynamicBuffer = .AddBuffer<ProjectM.Terrain.RevealedMap_Client>()

		.ResizeUninitialized(0x10000) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Terrain.RevealedMap_Client>()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldZoneAuthoring
	System.Void .ctor()
		this.ChunkSize = local1

		base..ctor()
		return


