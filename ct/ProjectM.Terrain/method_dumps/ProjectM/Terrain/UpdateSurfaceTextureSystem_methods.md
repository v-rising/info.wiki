Type: UpdateSurfaceTextureSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void OnCreate()
		System.Int64 local1 = 2
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunk>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainTag>()
		local2[1] = componentType2

		[instruction error - managed method being called is null]
		System.Int64 local6 = 1
		this._TerrainChunkQuery = constant19
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraUser>()
		local7[0] = componentType3

		[instruction error - managed method being called is null]
		System.Int64 local10 = 1
		this._CameraUserQuery = constant25
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.RecalculateSurfaceColorsEvent>()
		local11[0] = componentType4

		[instruction error - managed method being called is null]
		ulong local14 = 0
		this._RecalculateQuery = constant32
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local15 = 0
		this._ChunksInCamera = local14

		..ctor()
		this._CullingPlanes = local15

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		this.UpdateTextureManager()
		ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager = this._SurfaceTextureManager
		ulong local24 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SurfaceTextureManager, local24) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager2 = this._SurfaceTextureManager

		    System.Boolean isValid = _SurfaceTextureManager2.IsValid

		    if (isValid != False)
		        ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager3 = this._SurfaceTextureManager

		        .DeallocateAllActiveChunks()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void UpdateTextureManager()
		ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager = this._SurfaceTextureManager
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SurfaceTextureManager, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager2 = this._SurfaceTextureManager

		    System.Boolean isValid = _SurfaceTextureManager2.IsValid

		    if (isValid != False)
                goto INSN_182A30E69
            endif
		endif
        

		System.Boolean boolean2 = ProjectM.Terrain.SurfaceTextureManager.TryFindSingleton()

		if (boolean2 != False)
            goto INSN_182A30E69
        endif

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.String string = System.String.Concat("Failed to find SurfaceTextureManager when starting up UpdateSurfaceTextureSystem in world ", Name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_182A30E69:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void OnDestroy()

		.Dispose()
		throw new System.MissingMethodException()
		ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager = this._SurfaceTextureManager
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SurfaceTextureManager, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager2 = this._SurfaceTextureManager

		    System.Boolean isValid = _SurfaceTextureManager2.IsValid

		    if (isValid != False)
		        ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager3 = this._SurfaceTextureManager

		        .DeallocateAllActiveChunks()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()

		base.CompleteDependency()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CameraUserQuery = this._CameraUserQuery

		UnityEngine.Camera camera = ProjectM.CameraUtilities.FindActiveCamera(entityManager, _CameraUserQuery) //(EntityManager entityManager, EntityQuery cameraUserQuery)
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(camera, local13) //(Object x, Object y)

		if (boolean == False)

		    this.UpdateTextureManager()

		    .Clear()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float4> _CullingPlanes = this._CullingPlanes

		    Unity.Rendering.FrustumPlanes.FromCamera(camera, _CullingPlanes) //(Camera camera, NativeArray`1 planes)

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunk> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.TerrainChunk>()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float4> _CullingPlanes2 = this._CullingPlanes
		    Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk> _ChunksInCamera = this._ChunksInCamera
		    Unity.Entities.EntityQuery _TerrainChunkQuery = this._TerrainChunkQuery

		    Unity.Entities.JobChunkExtensions.Run<ProjectM.Terrain.UpdateSurfaceTextureSystem/FindChunksInCameraJob>()
		    ProjectM.Terrain.SurfaceTextureManager _SurfaceTextureManager = this._SurfaceTextureManager
		    System.Int32 _FrameCount = this._FrameCount
		    Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk> _ChunksInCamera2 = this._ChunksInCamera
		    ulong local30 = 0
		    System.Int32 112 = 112

		    System.Int32 length = .Length

		    ..ctor(length, 3) //(Int32 capacity, Allocator allocator)

		    System.Boolean isValid = _SurfaceTextureManager.IsValid

		    if (isValid != False)
		        ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator _Allocator = _SurfaceTextureManager._Allocator
		        Unity.Collections.NativeQueue`1<System.Byte> freeTextures = _SurfaceTextureManager._Allocator.FreeTextures
		        Unity.Collections.Allocator m_AllocatorLabel = _SurfaceTextureManager._Allocator.FreeTextures.m_AllocatorLabel
		        System.Int32 m_Length = _SurfaceTextureManager._Allocator.TextureIndexData.m_Length

		        Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.SurfaceTextureManager/UpdateChunkBindingsJob>()

		        _SurfaceTextureManager.UpdateGlobalIndexMap()
		    endif
            

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_182A304C8
            endif

		    ProjectM.Terrain.TerrainChunk item = .Item

		    System.Boolean boolean2 = .TryGetValue(item, local1) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_182A304AC
            endif

		    if ( != 2)
                goto INSN_182A304AC
            endif

		    this.UpdateChunkTexture()

		    INSN_182A304AC:
		    local1 += 1

		    System.Int32 length3 = .Length

		    INSN_182A304C8:

		    System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		    if (isEmptyIgnoreFilter != False)
                goto INSN_182A305F5
            endif

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.RecalculateSurfaceColorsEvent> nativeArray = .ToComponentDataArray<ProjectM.Terrain.RecalculateSurfaceColorsEvent>()

		    while (local1 < )
		        System.Int32 0 = 0

		        System.Boolean boolean3 = .TryGetValue(_ChunksInCamera2, local1) //(TKey key, TValue& item)

		        if (boolean3 != False)

		            if ( == 1)

		                this.UpdateChunkTexture()
		            endif
                    
		            local1 += 1
		        endwhile
                
		        throw new System.MissingMethodException()

		        if (local58 != 0)
                    goto INSN_182A3062E
                endif

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        .DestroyEntity()

		        INSN_182A305F5:

		        .Dispose()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_182A3062E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void UpdateChunkTexture(ProjectM.Terrain.SurfaceTextureManager surfaceTextureManager, ProjectM.Terrain.TerrainChunkLookup chunkLookup, ProjectM.Terrain.TerrainChunk terrainChunk, System.Boolean updateControlAndIndexMap, System.Boolean updateHeights)
		ulong local7 = 0

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()

		System.Boolean boolean = chunkLookup.TryGetChunk()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.SurfaceControlColors>(local7) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Terrain.SurfaceControlIndexes>(local7) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.Terrain.ChunkTerrainHeights>(local7) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceControlColors> buffer = this.GetBuffer<ProjectM.Terrain.SurfaceControlColors>()

		                Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer = this.Reinterpret<UnityEngine.Color32>()

		                Unity.Collections.NativeArray`1<T> nativeArray = this.AsNativeArray()

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceControlIndexes> buffer2 = this.GetBuffer<ProjectM.Terrain.SurfaceControlIndexes>()

		                Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer2 = this.Reinterpret<UnityEngine.Color32>()

		                Unity.Collections.NativeArray`1<T> nativeArray2 = this.AsNativeArray()
		                ulong local33 = 0

		                ProjectM.Terrain.ChunkSceneId chunkSceneId2 = ProjectM.Terrain.ChunkSceneId.Create()

		                System.Boolean boolean5 = chunkLookup.TryGetChunk()

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    System.Boolean boolean6 = .HasComponent<ProjectM.Terrain.SurfaceControlColors>(local7) //(Entity entity)

		                    if (boolean6 != False)

		                        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                        System.Boolean boolean7 = .HasComponent<ProjectM.Terrain.SurfaceControlIndexes>(local7) //(Entity entity)

		                        if (boolean7 != False)
		                            System.Int32 2 = 2

		                            Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceControlColors> buffer3 = .GetBuffer<ProjectM.Terrain.SurfaceControlColors>()

		                            Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer3 = .Reinterpret<UnityEngine.Color32>()

		                            Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		                            Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceControlIndexes> buffer4 = .GetBuffer<ProjectM.Terrain.SurfaceControlIndexes>()

		                            Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer4 = .Reinterpret<UnityEngine.Color32>()

		                            Unity.Collections.NativeArray`1<T> nativeArray4 = .AsNativeArray()
		                        else
		                        endif
                                

		                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                        System.Boolean boolean8 = .HasComponent<ProjectM.Terrain.SurfaceTileEnabledStates>(local7) //(Entity entity)

		                        if (boolean8 == False)
                                    goto INSN_182A30B5A
                                endif
		                        System.Int32 1 = 1

		                        Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceTileEnabledStates> buffer5 = this.GetBuffer<ProjectM.Terrain.SurfaceTileEnabledStates>()

		                        Unity.Entities.DynamicBuffer`1<System.Boolean> dynamicBuffer5 = this.Reinterpret<System.Boolean>()

		                        Unity.Collections.NativeArray`1<T> nativeArray5 = this.AsNativeArray()

		                        INSN_182A30B5A:

		                        surfaceTextureManager.UpdateChunkControlAndIndexMap()

		                        Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkTerrainHeights> buffer6 = this.GetBuffer<ProjectM.Terrain.ChunkTerrainHeights>()

		                        Unity.Entities.DynamicBuffer`1<System.UInt16> dynamicBuffer6 = this.Reinterpret<System.UInt16>()

		                        Unity.Collections.NativeArray`1<T> nativeArray6 = this.AsNativeArray()

		                        System.Boolean isValid = surfaceTextureManager.IsValid

		                        if (isValid == False)
                                    goto INSN_182A30D24
                                endif

		                        System.Boolean boolean9 = .TryGetValue()

		                        if (boolean9 == False)
                                    goto INSN_182A30D24
                                endif

		                        if (boolean9 != )
                                    goto INSN_182A30D24
                                endif

		                        Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.SurfaceTextureManager/UpdateHeightTextureJob>()
		                        UnityEngine.Texture2DArray _HeightMaps = surfaceTextureManager._HeightMaps

		                        _HeightMaps.SetPixelData<System.Byte>()
		                        UnityEngine.Texture2DArray _HeightMaps2 = surfaceTextureManager._HeightMaps

		                        _HeightMaps2.Apply()

		                        INSN_182A30D24:
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


