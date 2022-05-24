Type: WorldInstanceZoneAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldInstanceZoneAuthoring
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

	Declaring Type: ProjectM.Terrain.WorldInstanceZoneAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		UnityEngine.Transform transform = base.transform

		UnityEngine.Transform parent = transform.parent
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(parent, local10) //(Object x, Object y)

		if (boolean != False)
		else

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Transform parent2 = transform2.parent

		    ProjectM.Terrain.WorldZoneCollectionAuthoring component = parent2.GetComponent<ProjectM.Terrain.WorldZoneCollectionAuthoring>()
		endif
        
		ulong local19 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local19) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1811F40FC
        endif
		ProjectM.Terrain.WorldAsset worldAsset = component.WorldAsset
		ulong local23 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(worldAsset, local23) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_1811F40FC
        endif
		ProjectM.Terrain.WorldAsset worldAsset2 = component.WorldAsset
		ulong local26 = 0
		ulong local27 = 0
		ProjectM.Terrain.WorldAsset/Chunk[] chunks = worldAsset2.Chunks
		System.Int32 length = chunks.Length

		if (local27 >= length)
            goto INSN_1811F40FC
        endif
		ProjectM.Terrain.WorldAsset/Chunk chunk = chunks[local26]
		ProjectM.Terrain.WorldZone zoneInstanceType = this.ZoneInstanceType

		if (chunk.WorldZone != zoneInstanceType)
            goto INSN_1811F40EC
        endif
		ulong local32 = 0
		ulong local33 = 0
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture> instanceTextures = this.InstanceTextures

		if (local33 >= )
            goto INSN_1811F3E4E
        endif

		Unity.Mathematics.int2 chunkCoordinate = chunk.ChunkCoordinate

		if ( != chunkCoordinate)
            goto INSN_1811F3DD1
        endif

		if ( == chunkCoordinate)
            goto INSN_1811F3DD5
        endif

		INSN_1811F3DD1:
		local33 += 1

		INSN_1811F3DD5:
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture> instanceTextures2 = this.InstanceTextures
		  = chunkCoordinate.

		if (local32 == 0)
            goto INSN_1811F3E06
        endif
		  = local32.

		INSN_1811F3E06:
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture> instanceTextures3 = this.InstanceTextures
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture> instanceTextures4 = this.InstanceTextures

		INSN_1811F3E4E:

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Component component)
		ProjectM.Terrain.WorldZone zoneInstanceType2 = this.ZoneInstanceType

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = .AddComponentData<ProjectM.Terrain.WorldZoneId>()
		ulong local52 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(local32, local52) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_1811F3F72
        endif

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("World Map Issue: Map texture was null for ", name, "! Is it not generated?") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)
		local26 += 1

		INSN_1811F3F72:
		ProjectM.Terrain.ManagedWorldZoneData managedWorldZoneData = new ProjectM.Terrain.ManagedWorldZoneData()

		managedWorldZoneData..ctor()
		managedWorldZoneData.MapTexture = local32

		Unity.Mathematics.int2 chunkCoordinate2 = chunk.ChunkCoordinate

		UnityEngine.Matrix4x4 matrix4x4 = ProjectM.Terrain.WorldZoneCollectionAuthoring.CalculateMapProjectionMatrix()

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		managedWorldZoneData.ProjectionMatrix = constant91
		Unity.Mathematics.float4 float4 = float4x4.c1
		managedWorldZoneData.ProjectionMatrix.c1 = float4
		Unity.Mathematics.float4 float42 = float4x4.c2
		managedWorldZoneData.ProjectionMatrix.c2 = float42
		Unity.Mathematics.float4 float43 = float4x4.c3
		managedWorldZoneData.ProjectionMatrix.c3 = float43

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Terrain.ManagedWorldZoneData>()

		System.Boolean boolean6 = .AddComponentData<ProjectM.Terrain.WorldZoneTextureProjectionMatrix>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.RevealedMap_Client> dynamicBuffer = .AddBuffer<ProjectM.Terrain.RevealedMap_Client>()

		.ResizeUninitialized(0x10000) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Terrain.RevealedMap_Client>()

		INSN_1811F40EC:
		local26 += 1

		INSN_1811F40FC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldInstanceZoneAuthoring
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture> list = new System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture>()

		list..ctor()
		this.InstanceTextures = list

		base..ctor()
		return


