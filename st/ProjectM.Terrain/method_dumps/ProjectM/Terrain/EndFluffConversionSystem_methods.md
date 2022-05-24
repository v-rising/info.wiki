Type: EndFluffConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EndFluffConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.World world = base.World

		ProjectM.Terrain.BeginFluffConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.BeginFluffConversionSystem>()
		System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext> fluffConversionContexts = existingSystem.FluffConversionContexts

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local1.
		    ulong local14 = 0

		    System.Boolean boolean2 = this.CanBatch()

		    if (boolean2 != False)

		        UnityEngine.MeshFilter component = this.GetComponent<UnityEngine.MeshFilter>()

		        UnityEngine.Mesh sharedMesh = component.sharedMesh

		        System.Int32 vertexCount = sharedMesh.vertexCount
		        System.Int64 local21 = 0x2710
		        System.Int32 64 = 64

		        System.Int32 int32 = UnityEngine.Mathf.Min(local21, 64) //(Int32 a, Int32 b)
		        ProjectM.Terrain.Grouper grouper = new ProjectM.Terrain.Grouper()

		        grouper..ctor()
		        ulong local26 = 0

		        while (local26 < )
		            System.Int64 local27 = local26 * 44
		              = local1.

		            if (local26 != 0)

		                grouper.AddPoint()
		            endif
                    
		            local26 += 1
		        endwhile
                

		        grouper.PerformGrouping(int32) //(Int32 maxCountInGroup)
		          = local1.
		        System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>> Groups = grouper.<Groups>k__BackingField

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_1818119D9
                endif
		        System.Int64 local34 = 0x7FFFFFFF
		        System.Int64 local35 = 0x80000000
		          = .

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		        T current = enumerator3.current

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_1818110A8
                endif
		        System.Int64 local43 = local4 * 44
		          = local1.

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_181810FE1
                endif

		        INSN_181810FE1:

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_181811002
                endif

		        INSN_181811002:

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_181811023
                endif

		        INSN_181811023:

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_18181104E
                endif

		        INSN_18181104E:

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_18181106D
                endif

		        INSN_18181106D:

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_18181108E
                endif

		        INSN_18181108E:

		        INSN_1818110A8:
		        local6 += 1

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_181811B45
                endif

		        if (local6 == 0)
                    goto INSN_181811162
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181811162:
		        System.Int32 1 = 1
		        local4 += 1

		        Unity.Mathematics.int2 rootBoundsSize = this.GetRootBoundsSize()

		        Unity.Mathematics.int2 extendBoundsSize = this.GetExtendBoundsSize()
		        ulong local62 = 0
		        ulong local63 = 0

		        [instruction error - managed method being called is null]
		        ulong local64 = 0
		        local62 -= local57
		        local63 -= local57
		        local57 += constant105
		        System.Int32 local65 = rootBoundsSize.x
		        if (rootBoundsSize <= extendBoundsSize) System.Int32 local66 = extendBoundsSize.x
		        if (rootBoundsSize <= extendBoundsSize) System.Int32 local67 = extendBoundsSize.x
		        System.Int32 local68 = local66 - 1
		         -= local68
		        local63 -= local68
		        System.Int32 0 = 0
		        local68 += local1

		        UnityEngine.GameObject gameObject = this.gameObject

		        Unity.Entities.Entity primaryEntity = .GetPrimaryEntity(gameObject) //(Object uobject)

		        Unity.Entities.Entity entity = .CreateAdditionalEntity()

		        ProjectM.Terrain.BeginFluffConversionSystem.AddTerrainChunkBindng()

		        Unity.Entities.EntityManager dstEntityManager = .DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceFluffBuffer> dynamicBuffer = .AddBuffer<ProjectM.Terrain.SurfaceFluffBuffer>()

		        System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()
		        T current2 = enumerator4.current

		        System.Boolean boolean5 = .MoveNext()

		        if (boolean5 == False)
                    goto INSN_1818115D0
                endif
		        System.Int64 local86 = local4 * 44
		          = local1.

		        System.Int32 int322 = .Add(local4) //(T elem)

		        INSN_1818115D0:
		        local56 += 1

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_181811B56
                endif

		        if (local56 == 0)
                    goto INSN_181811687
                endif
		        System.Int32 local93 = local56 - 1

		        INSN_181811687:

		        Unity.Entities.EntityManager dstEntityManager2 = .DstEntityManager

		        System.Boolean boolean6 = .AddComponentData<Unity.Transforms.Translation>()

		        Unity.Entities.EntityManager dstEntityManager3 = .DstEntityManager

		        Unity.Rendering.RenderBounds componentData = .GetComponentData<Unity.Rendering.RenderBounds>()

		        Unity.Mathematics.int2 size = .GetSize()
		        ulong local102 = 0

		        Unity.Entities.EntityManager dstEntityManager4 = .DstEntityManager

		        System.Boolean boolean7 = .AddComponentData<Unity.Rendering.RenderBounds>(entity, local102) //(Entity entity, T componentData)

		        ProjectM.Terrain.TerrainChunk coordinate = .GetCoordinate()
		          = local1.
		          = local1.
		          = local1.
		          = local1.
		          = local1.
		          = local1.
		          = local1.

		        Unity.Entities.EntityManager dstEntityManager5 = .DstEntityManager

		        System.Boolean boolean8 = .AddComponentData<ProjectM.Terrain.ChunkFluffSegmentPrefab>()

		        if ( == 0)
                    goto INSN_181810D90
                endif

		        Unity.Entities.EntityManager dstEntityManager6 = .DstEntityManager

		        System.Boolean boolean9 = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		        INSN_1818119D9:
		        local93 += 1

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_181811B7A
                endif

		        if (local93 != 0)
		            System.Int32 local127 = local93 - 1
		            local93 = local127

		            if ( == 0x4CF)
		                local93 = local127
		            endif
                    
		              = local1.

		            System.String string = System.String.Format("Fluff prefab can't batch {0} Check the prefab for content test errors!", local14) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_181811BA3
                endif

		        existingSystem.ClearFluffContexts()
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181811B45:
		        throw new System.NullReferenceException()

		        INSN_181811B56:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181811B7A:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181811BA3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EndFluffConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EndFluffConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


