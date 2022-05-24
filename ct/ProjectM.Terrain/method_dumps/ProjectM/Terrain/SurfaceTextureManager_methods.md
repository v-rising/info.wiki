Type: SurfaceTextureManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	static System.Boolean TryFindSingleton(ProjectM.Terrain.SurfaceTextureManager& surfaceTextureManager)
		ulong local1 = 0
		ProjectM.Terrain.SurfaceTextureManager _Singleton = ProjectM.Terrain.SurfaceTextureManager._Singleton
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Singleton, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.SurfaceTextureManager _Singleton2 = ProjectM.Terrain.SurfaceTextureManager._Singleton

		    System.Boolean isValid = _Singleton2.IsValid

		    if (isValid == False)
		        ProjectM.Terrain.SurfaceTextureManager _Singleton3 = ProjectM.Terrain.SurfaceTextureManager._Singleton

		        UnityEngine.GameObject gameObject = _Singleton3.gameObject

		        UnityEngine.Object.DestroyImmediate(gameObject) //(Object obj)
		        ProjectM.Terrain.SurfaceTextureManager._Singleton = local1
		    endif
            
		    ProjectM.Terrain.SurfaceTextureManager _Singleton4 = ProjectM.Terrain.SurfaceTextureManager._Singleton
		    ulong local16 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Singleton4, local16) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182A2A333
            endif
		    ulong local18 = 0

		    System.Int32 sceneCount = UnityEngine.SceneManagement.SceneManager.sceneCount

		    if (local1 >= sceneCount)
                goto INSN_182A2A1E3
            endif

		    UnityEngine.SceneManagement.Scene sceneAt = UnityEngine.SceneManagement.SceneManager.GetSceneAt(local1) //(Int32 index)

		    System.Boolean isLoaded = .isLoaded

		    if (isLoaded == False)
                goto INSN_182A2A1DC
            endif

		    UnityEngine.GameObject[] rootGameObjects = .GetRootGameObjects()
		    System.Func`2<UnityEngine.GameObject,System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.SurfaceTextureManager>> <>9__1_0 = ProjectM.Terrain.SurfaceTextureManager/<>c.<>9__1_0

		    if (<>9__1_0 != 0)
                goto INSN_182A2A162
            endif
		    ProjectM.Terrain.SurfaceTextureManager/<>c <>c = ProjectM.Terrain.SurfaceTextureManager/<>c.<>9
		    System.Func`2<UnityEngine.GameObject,System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.SurfaceTextureManager>> func = new System.Func`2<UnityEngine.GameObject,System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.SurfaceTextureManager>>()

		    func..ctor(<>c, {'<TryFindSingleton>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Terrain.SurfaceTextureManager/<>c.<>9 = func

		    INSN_182A2A162:

		    System.Collections.Generic.IEnumerable`1<UnityEngine.GameObject> iEnumerable = System.Linq.Enumerable.SelectMany<UnityEngine.GameObject, ProjectM.Terrain.SurfaceTextureManager>(rootGameObjects, func) //(IEnumerable`1 source, Func`2 selector)

		    ProjectM.Terrain.SurfaceTextureManager surfaceTextureManager = System.Linq.Enumerable.FirstOrDefault<ProjectM.Terrain.SurfaceTextureManager>(iEnumerable) //(IEnumerable`1 source)
		    ProjectM.Terrain.SurfaceTextureManager._Singleton = surfaceTextureManager
		    ProjectM.Terrain.SurfaceTextureManager _Singleton5 = ProjectM.Terrain.SurfaceTextureManager._Singleton
		    ulong local33 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_Singleton5, local33) //(Object x, Object y)

		    if (boolean3 != False)
                goto INSN_182A2A1E3
            endif

		    INSN_182A2A1DC:
		    local1 += 1

		    INSN_182A2A1E3:
		    ProjectM.Terrain.SurfaceTextureManager _Singleton6 = ProjectM.Terrain.SurfaceTextureManager._Singleton
		    ulong local37 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(_Singleton6, local37) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_182A2A2EF
            endif

		    ProjectM.Terrain.SurfaceTextureManager surfaceTextureManager2 = UnityEngine.Resources.Load<ProjectM.Terrain.SurfaceTextureManager>("SurfaceTextureManager") //(String path)

		    ProjectM.Terrain.SurfaceTextureManager surfaceTextureManager3 = UnityEngine.Object.Instantiate<ProjectM.Terrain.SurfaceTextureManager>(surfaceTextureManager2) //(T original)
		    ProjectM.Terrain.SurfaceTextureManager._Singleton = surfaceTextureManager3
		    ProjectM.Terrain.SurfaceTextureManager _Singleton7 = ProjectM.Terrain.SurfaceTextureManager._Singleton

		    _Singleton7.name = "SurfaceTextureManager (Temporary Instance)"
		    ProjectM.Terrain.SurfaceTextureManager _Singleton8 = ProjectM.Terrain.SurfaceTextureManager._Singleton

		    UnityEngine.GameObject gameObject2 = _Singleton8.gameObject
		    System.Int32 52 = 52

		    gameObject2.hideFlags = 52

		    INSN_182A2A2EF:
		    ulong local47 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying == False)
                goto INSN_182A2A333
            endif
		    ProjectM.Terrain.SurfaceTextureManager _Singleton9 = ProjectM.Terrain.SurfaceTextureManager._Singleton

		    UnityEngine.Object.DontDestroyOnLoad(_Singleton9) //(Object target)

		    INSN_182A2A333:
		    ProjectM.Terrain.SurfaceTextureManager _Singleton10 = ProjectM.Terrain.SurfaceTextureManager._Singleton
		    surfaceTextureManager. = _Singleton10

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality()
		    return boolean5
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Boolean get_IsValid()

		if (this._Exists != False)
		    UnityEngine.RenderTexture _IndexCornerTexture = this._IndexCornerTexture
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(_IndexCornerTexture, local3) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.RenderTexture _WeightCornerTexture = this._WeightCornerTexture
		        ulong local7 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_WeightCornerTexture, local7) //(Object x, Object y)

		        if (boolean2 != False)
		            UnityEngine.Texture2DArray _HeightMaps = this._HeightMaps
		            ulong local11 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_HeightMaps, local11) //(Object x, Object y)

		            if (boolean3 != False)
		                UnityEngine.Texture2D _ChunkMappingTexture = this._ChunkMappingTexture
		                ulong local15 = 0

		                System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_ChunkMappingTexture, local15) //(Object x, Object y)

		                if (boolean4 != False)

		                    System.Boolean isValid = .IsValid
		                    return isValid
		                endif
                        
		                ulong local19 = 0
		                return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void OnEnable()
		this._Exists = True
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()
		ulong local2 = 0

		renderTexture..ctor()
		this._IndexCornerTexture = renderTexture
		UnityEngine.RenderTexture _IndexCornerTexture = this._IndexCornerTexture
		System.Int32 1 = 1

		_IndexCornerTexture.filterMode = 1
		UnityEngine.RenderTexture _IndexCornerTexture2 = this._IndexCornerTexture
		System.Int32 32 = 32

		_IndexCornerTexture2.volumeDepth = 32
		UnityEngine.RenderTexture _IndexCornerTexture3 = this._IndexCornerTexture

		_IndexCornerTexture3.enableRandomWrite = True
		UnityEngine.RenderTexture _IndexCornerTexture4 = this._IndexCornerTexture
		ulong local13 = 0

		_IndexCornerTexture4.useMipMap = local13
		UnityEngine.RenderTexture _IndexCornerTexture5 = this._IndexCornerTexture
		System.Int32 5 = 5

		_IndexCornerTexture5.dimension = 5
		UnityEngine.RenderTexture _IndexCornerTexture6 = this._IndexCornerTexture

		_IndexCornerTexture6.name = "Terrain_IndexCornerTexture"
		UnityEngine.RenderTexture _IndexCornerTexture7 = this._IndexCornerTexture

		System.Boolean boolean = _IndexCornerTexture7.Create()
		UnityEngine.RenderTexture renderTexture2 = new UnityEngine.RenderTexture()

		renderTexture2..ctor()
		this._WeightCornerTexture = renderTexture2
		UnityEngine.RenderTexture _WeightCornerTexture = this._WeightCornerTexture
		System.Int32 1 = 1

		_WeightCornerTexture.filterMode = 1
		UnityEngine.RenderTexture _WeightCornerTexture2 = this._WeightCornerTexture
		System.Int32 32 = 32

		_WeightCornerTexture2.volumeDepth = 32
		UnityEngine.RenderTexture _WeightCornerTexture3 = this._WeightCornerTexture

		_WeightCornerTexture3.enableRandomWrite = True
		UnityEngine.RenderTexture _WeightCornerTexture4 = this._WeightCornerTexture
		ulong local31 = 0

		_WeightCornerTexture4.useMipMap = local31
		UnityEngine.RenderTexture _WeightCornerTexture5 = this._WeightCornerTexture
		System.Int32 5 = 5

		_WeightCornerTexture5.dimension = 5
		UnityEngine.RenderTexture _WeightCornerTexture6 = this._WeightCornerTexture

		_WeightCornerTexture6.name = "Terrain_WeightCornerTexture"
		UnityEngine.RenderTexture _WeightCornerTexture7 = this._WeightCornerTexture

		System.Boolean boolean2 = _WeightCornerTexture7.Create()
		UnityEngine.Texture2DArray texture2DArray = new UnityEngine.Texture2DArray()
		System.Int32 8 = 8

		texture2DArray..ctor()
		this._HeightMaps = texture2DArray
		UnityEngine.Texture2DArray _HeightMaps = this._HeightMaps
		ulong local43 = 0

		_HeightMaps.filterMode = local43
		UnityEngine.Texture2DArray _HeightMaps2 = this._HeightMaps
		System.Int32 1 = 1

		_HeightMaps2.wrapMode = 1
		UnityEngine.Texture2DArray _HeightMaps3 = this._HeightMaps

		_HeightMaps3.name = "HeightMaps"
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()
		System.Int32 4 = 4

		texture2D..ctor(40, 40, 4, local2, local49) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)
		this._ChunkMappingTexture = texture2D
		UnityEngine.Texture2D _ChunkMappingTexture = this._ChunkMappingTexture
		ulong local52 = 0

		_ChunkMappingTexture.filterMode = local52
		UnityEngine.Texture2D _ChunkMappingTexture2 = this._ChunkMappingTexture
		System.Int32 1 = 1

		_ChunkMappingTexture2.wrapMode = 1
		UnityEngine.Texture2D _ChunkMappingTexture3 = this._ChunkMappingTexture

		_ChunkMappingTexture3.name = "ChunkMappingTexture"
		UnityEngine.Texture2D texture2D2 = new UnityEngine.Texture2D()
		System.Int32 4 = 4

		texture2D2..ctor(320, 320, 4, local2, local58) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)
		this._IndexMapUploadTexture = texture2D2
		ulong local60 = 0

		.filterMode = local60
		System.Int32 1 = 1

		.wrapMode = 1

		.name = "IndexMap"
		UnityEngine.Texture2D texture2D3 = new UnityEngine.Texture2D()
		System.Int32 4 = 4

		texture2D3..ctor(320, 320, 4, local2, local64) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)
		this._WeightMapUploadTexture = texture2D3
		ulong local66 = 0

		.filterMode = local66
		System.Int32 1 = 1

		.wrapMode = 1
		ulong local68 = 0

		.name = "ControlMap"

		..ctor(0x19000, local68, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._IndexMapData = 

		..ctor(0x19000, local68, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._WeightMapData = 

		..ctor(0x19000, local68, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._HeightMapData = 

		UnityEngine.ComputeShader computeShader = UnityEngine.Resources.Load<UnityEngine.ComputeShader>("TerrainTextureUploadShader") //(String path)
		this._TerrainTextureUploadShader = computeShader
		UnityEngine.Texture2DArray _HeightMaps4 = this._HeightMaps

		UnityEngine.Object.DontDestroyOnLoad(_HeightMaps4) //(Object target)
		UnityEngine.Texture2D _ChunkMappingTexture4 = this._ChunkMappingTexture

		UnityEngine.Object.DontDestroyOnLoad(_ChunkMappingTexture4) //(Object target)

		UnityEngine.Object.DontDestroyOnLoad(_ChunkMappingTexture4) //(Object target)

		UnityEngine.Object.DontDestroyOnLoad(_ChunkMappingTexture4) //(Object target)
		UnityEngine.RenderTexture _IndexCornerTexture8 = this._IndexCornerTexture

		UnityEngine.Object.DontDestroyOnLoad(_IndexCornerTexture8) //(Object target)
		UnityEngine.RenderTexture _WeightCornerTexture8 = this._WeightCornerTexture

		UnityEngine.Object.DontDestroyOnLoad(_WeightCornerTexture8) //(Object target)
		UnityEngine.Texture2D _ChunkMappingTexture5 = this._ChunkMappingTexture
		ulong local87 = 0

		System.Int32 width = _ChunkMappingTexture5.width

		if (local87 < width)
		    UnityEngine.Texture2D _ChunkMappingTexture6 = this._ChunkMappingTexture

		    System.Int32 width2 = _ChunkMappingTexture6.width
		    UnityEngine.Texture2D _ChunkMappingTexture7 = this._ChunkMappingTexture

		    if (local87 < width2)

		        [instruction error - managed method being called is null]

		        UnityEngine.Color color = UnityEngine.Color32.op_Implicit()

		        _ChunkMappingTexture7.SetPixel()
		        local87 += 1
		    endif
            
		    local87 += 1
		endif
        
		UnityEngine.Texture2D _ChunkMappingTexture8 = this._ChunkMappingTexture

		_ChunkMappingTexture8.Apply()
		ulong local97 = 0
		System.Int32 8 = 8

		_ChunkMappingTexture8..ctor(8) //(Int32 maxActiveTextureCount)
		SurfacePalette _SurfacePalette = this._SurfacePalette
		this._Allocator = 
		this._Allocator.FreeTextures = 
		this._Allocator.FreeTextures.m_AllocatorLabel = 
		this._Allocator.TextureIndexData.m_Length = 

		this.UpdateGlobalShaderVariables(_SurfacePalette) //(SurfacePalette surfacePalette)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void Update()
		SurfacePalette _SurfacePalette = this._SurfacePalette

		this.UpdateGlobalShaderVariables(_SurfacePalette) //(SurfacePalette surfacePalette)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void OnDisable()

		if (this._Exists != False)
		    this._Exists = False

		    .Dispose()
		    UnityEngine.RenderTexture _IndexCornerTexture = this._IndexCornerTexture
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(_IndexCornerTexture, local4) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.RenderTexture _IndexCornerTexture2 = this._IndexCornerTexture

		        _IndexCornerTexture2.Release()
		    endif
            
		    UnityEngine.RenderTexture _WeightCornerTexture = this._WeightCornerTexture
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_WeightCornerTexture, local10) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182A29435
            endif
		    UnityEngine.RenderTexture _WeightCornerTexture2 = this._WeightCornerTexture

		    _WeightCornerTexture2.Release()

		    INSN_182A29435:
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void OnDestroy()

		if (this._Exists != False)
		    this._Exists = False

		    .Dispose()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void DeallocateAllActiveChunks()

		.DeallocateAllActiveChunks()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void UpdateGlobalShaderVariables(SurfacePalette surfacePalette)
		ulong local2 = 0
		this._SurfacePalette = surfacePalette
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (surfacePalette != 0)
		else
		endif
        
		UnityEngine.RenderTexture _IndexCornerTexture = this._IndexCornerTexture
		UnityEngine.RenderTexture _WeightCornerTexture = this._WeightCornerTexture
		UnityEngine.Texture2DArray _HeightMaps = this._HeightMaps
		UnityEngine.Texture2D _ChunkMappingTexture = this._ChunkMappingTexture

		if (surfacePalette == 0)
            goto INSN_182A2B7D6
        endif

		INSN_182A2B7D6:

		UnityEngine.Shader.SetGlobalTexture("g_TerrainBaseMaps", local3) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainMaskMaps", local3) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainNormalMaps", local3) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainIndexMaps", _IndexCornerTexture) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainControlMaps", _WeightCornerTexture) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainHeightMaps", _HeightMaps) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainChunkMappingMap", _ChunkMappingTexture) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalVector("g_TerrainChunkMapTextureScale", local2) //(String name, Vector4 value)

		UnityEngine.Shader.SetGlobalVector("g_TerrainWorldSpaceOffset", local2) //(String name, Vector4 value)

		UnityEngine.Shader.SetGlobalVector("g_TerrainWorldScale", local2) //(String name, Vector4 value)

		UnityEngine.Shader.SetGlobalFloat("g_TerrainUvScale", 1) //(String name, Single value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	static System.Void SetGlobalTerrainShaderProperties(UnityEngine.Texture2DArray baseMaps, UnityEngine.Texture2DArray maskMaps, UnityEngine.Texture2DArray normalMaps, UnityEngine.Texture indexTextures, UnityEngine.Texture weightTextures, UnityEngine.Texture2DArray heightTextures, UnityEngine.Texture2D chunkMappingTexture, UnityEngine.Vector4 chunkMapTextureScale, UnityEngine.Vector4 worldSpaceOffset, UnityEngine.Vector4 worldScale, System.Single uvScale)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainBaseMaps", baseMaps) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainMaskMaps", maskMaps) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainNormalMaps", normalMaps) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture("g_TerrainIndexMaps", indexTextures) //(String name, Texture value)

		UnityEngine.Shader.SetGlobalTexture()

		UnityEngine.Shader.SetGlobalTexture()

		UnityEngine.Shader.SetGlobalTexture()

		UnityEngine.Shader.SetGlobalVector()

		UnityEngine.Shader.SetGlobalVector()

		UnityEngine.Shader.SetGlobalVector()

		UnityEngine.Shader.SetGlobalFloat()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void UpdateGlobalIndexMap()

		System.Boolean isValid = this.IsValid

		if (isValid != False)

		    System.Int32 length = .Length

		    if (length != 0)
		        ulong local4 = 0

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            T item = .Item
		            UnityEngine.Texture2D _ChunkMappingTexture = this._ChunkMappingTexture
		              = .

		            [instruction error - managed method being called is null]

		            UnityEngine.Color color = UnityEngine.Color32.op_Implicit()

		            _ChunkMappingTexture.SetPixel()
		            local4 += 1

		            System.Int32 length3 = .Length
		        endif
                
		        UnityEngine.Texture2D _ChunkMappingTexture2 = this._ChunkMappingTexture

		        _ChunkMappingTexture2.Apply()

		        .Clear()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void Deallocate(ProjectM.Terrain.TerrainChunk terrainChunk, System.Boolean applyGlobalIndexMap)

		System.Boolean isValid = this.IsValid

		if (isValid != False)

		    System.Boolean boolean = .DeallocateChunk(terrainChunk) //(TerrainChunk terrainChunk)

		    if (applyGlobalIndexMap != False)

		        this.UpdateGlobalIndexMap()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	ProjectM.Terrain.SurfaceAllocationState TryManualAllocation(ProjectM.Terrain.TerrainChunk terrainChunk, System.Int32 currentFrame, System.Boolean applyGlobalIndexMap)

		System.Boolean isValid = this.IsValid

		if (isValid != False)

		    System.Boolean boolean = .ContainsKey(terrainChunk) //(TKey key)

		    if (boolean == False)

		        System.Int32 count = .Count

		        if (count == 0)

		            .FindOldestAllocation()
		            Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceTextureManager/TextureIndexData> textureIndexData = this._Allocator.TextureIndexData

		            System.Boolean boolean2 = .DeallocateChunk()

		            if (boolean2 == False)
                        goto INSN_182A2A4C7
                    endif
		        endif
                

		        System.Byte byte = .AllocateChunk(terrainChunk, currentFrame) //(TerrainChunk terrainChunk, Int32 currentFrame)

		        if (applyGlobalIndexMap == False)
                    goto INSN_182A2A499
                endif

		        this.UpdateGlobalIndexMap()

		        INSN_182A2A499:
		        return 2
		    endif
            
		endif
        

		INSN_182A2A4C7:
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("Deallocate chunk failure?") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void UpdateChunkControlAndIndexMap(ProjectM.Terrain.TerrainChunk terrainChunk, Unity.Collections.NativeArray`1<UnityEngine.Color32> indexValues, Unity.Collections.NativeArray`1<UnityEngine.Color32> weightValues, ProjectM.Terrain.SurfaceTextureManager/SurfaceTextureMode mode, Unity.Collections.NativeArray`1<UnityEngine.Color32> additiveIndexValues, Unity.Collections.NativeArray`1<UnityEngine.Color32> additiveControlValues, Unity.Collections.NativeArray`1<System.Boolean> additiveEnabledStates)
		ulong local8 = 0
		ulong local10 = 0

		System.Boolean isValid = this.IsValid

		if (isValid != False)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		        System.Int32 m_Length = this._IndexMapData.m_Length

		        if ( != m_Length)
                    goto INSN_182A2B11F
                endif

		        if ( != m_Length)
                    goto INSN_182A2B11F
                endif

		        if (terrainChunk == 0)
                    goto INSN_182A2AD2A
                endif

		        if ( == m_Length)

		            if ( == m_Length)
		                System.Boolean local16 = terrainChunk == 1

		                if (terrainChunk == 1)

		                    local10..ctor()
		                    ulong local19 = 0
		                    System.Int32 1 = 1
		                    System.Int32 3 = 3

		                    local10..ctor(local19, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		                else

		                    ..ctor()
		                endif
                        
		                Unity.Collections.NativeArray`1<UnityEngine.Color32> _WeightMapData = this._WeightMapData
		                Unity.Collections.NativeArray`1<UnityEngine.Color32> _IndexMapData = this._IndexMapData

		                Unity.Collections.NativeArray`1<System.UInt32> nativeArray = .Reinterpret<System.UInt32>()

		                Unity.Collections.NativeArray`1<System.UInt32> nativeArray2 = .Reinterpret<System.UInt32>()

		                Unity.Collections.NativeArray`1<System.UInt32> nativeArray3 = .Reinterpret<System.UInt32>()

		                Unity.Collections.NativeArray`1<System.UInt32> nativeArray4 = .Reinterpret<System.UInt32>()

		                Unity.Collections.NativeArray`1<System.UInt32> nativeArray5 = .Reinterpret<System.UInt32>()

		                Unity.Collections.NativeArray`1<System.UInt32> nativeArray6 = .Reinterpret<System.UInt32>()

		                Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.SurfaceTextureManager/MergeCoreAndAdditiveTexturesJob>()

		                if (terrainChunk != 1)
                            goto INSN_182A2ACC4
                        endif
		                throw new System.MissingMethodException()
		                throw new System.MissingMethodException()

		                INSN_182A2ACC4:
		                throw new System.MissingMethodException()
		            else

		                UnityEngine.Debug.LogError("Invalid Length") //(Object message)
		            endif
                    
		            return

		            INSN_182A2AD2A:
		        endif
                
		        UnityEngine.Texture2D _IndexMapUploadTexture = this._IndexMapUploadTexture

		        _IndexMapUploadTexture.SetPixelData<UnityEngine.Color32>()
		        UnityEngine.Texture2D _IndexMapUploadTexture2 = this._IndexMapUploadTexture

		        _IndexMapUploadTexture2.Apply()
		        UnityEngine.Texture2D _WeightMapUploadTexture = this._WeightMapUploadTexture

		        _WeightMapUploadTexture.SetPixelData<UnityEngine.Color32>()
		        UnityEngine.Texture2D _WeightMapUploadTexture2 = this._WeightMapUploadTexture

		        _WeightMapUploadTexture2.Apply()
		        UnityEngine.ComputeShader _TerrainTextureUploadShader = this._TerrainTextureUploadShader

		        _TerrainTextureUploadShader.SetInt("_TargetArrayIndex", local9) //(String name, Int32 val)
		        UnityEngine.Texture2D _IndexMapUploadTexture3 = this._IndexMapUploadTexture
		        UnityEngine.ComputeShader _TerrainTextureUploadShader2 = this._TerrainTextureUploadShader

		        System.Int32 width = _IndexMapUploadTexture3.width

		        _TerrainTextureUploadShader2.SetInt("_TextureSize", width) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader3 = this._TerrainTextureUploadShader
		        System.Int32 8 = 8

		        _TerrainTextureUploadShader3.SetInt("_TextureArraySliceCount", 8) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader4 = this._TerrainTextureUploadShader

		        _TerrainTextureUploadShader4.SetInt("_CornerIndex", local10) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader5 = this._TerrainTextureUploadShader
		        UnityEngine.Texture2D _IndexMapUploadTexture4 = this._IndexMapUploadTexture
		        ulong local63 = 0

		        _TerrainTextureUploadShader5.SetTexture(local63, "_IndexMapUploadTexture", _IndexMapUploadTexture4) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader6 = this._TerrainTextureUploadShader
		        UnityEngine.Texture2D _WeightMapUploadTexture3 = this._WeightMapUploadTexture
		        ulong local66 = 0

		        _TerrainTextureUploadShader6.SetTexture(local66, "_WeightMapUploadTexture", _WeightMapUploadTexture3) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader7 = this._TerrainTextureUploadShader
		        UnityEngine.RenderTexture _IndexCornerTexture = this._IndexCornerTexture
		        ulong local69 = 0

		        _TerrainTextureUploadShader7.SetTexture(local69, "_IndexCornerTexture", _IndexCornerTexture) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader8 = this._TerrainTextureUploadShader
		        UnityEngine.RenderTexture _WeightCornerTexture = this._WeightCornerTexture
		        ulong local72 = 0

		        _TerrainTextureUploadShader8.SetTexture(local72, "_WeightCornerTexture", _WeightCornerTexture) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader9 = this._TerrainTextureUploadShader
		        ulong local75 = 0

		        _TerrainTextureUploadShader9.Dispatch(local75, 40, 40, local74) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		        local10 += 1
		        UnityEngine.ComputeShader _TerrainTextureUploadShader10 = this._TerrainTextureUploadShader
		        UnityEngine.Texture2D _IndexMapUploadTexture5 = this._IndexMapUploadTexture

		        _TerrainTextureUploadShader10.SetTexture(1, "_IndexMapUploadTexture", _IndexMapUploadTexture5) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader11 = this._TerrainTextureUploadShader
		        UnityEngine.Texture2D _WeightMapUploadTexture4 = this._WeightMapUploadTexture

		        _TerrainTextureUploadShader11.SetTexture(1, "_WeightMapUploadTexture", _WeightMapUploadTexture4) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader12 = this._TerrainTextureUploadShader
		        UnityEngine.RenderTexture _IndexCornerTexture2 = this._IndexCornerTexture

		        _TerrainTextureUploadShader12.SetTexture(1, "_IndexCornerTexture", _IndexCornerTexture2) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader13 = this._TerrainTextureUploadShader
		        UnityEngine.RenderTexture _WeightCornerTexture2 = this._WeightCornerTexture

		        _TerrainTextureUploadShader13.SetTexture(1, "_WeightCornerTexture", _WeightCornerTexture2) //(Int32 kernelIndex, String name, Texture texture)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader14 = this._TerrainTextureUploadShader
		        ulong local86 = 0

		        _TerrainTextureUploadShader14.SetInt("_IsEdgeX", local86) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader15 = this._TerrainTextureUploadShader

		        _TerrainTextureUploadShader15.SetInt("_CornerIndex", local10) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader16 = this._TerrainTextureUploadShader

		        _TerrainTextureUploadShader16.Dispatch(1, local10, 1, local90) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		        local10 += 1
		        UnityEngine.ComputeShader _TerrainTextureUploadShader17 = this._TerrainTextureUploadShader
		        System.Int32 1 = 1

		        _TerrainTextureUploadShader17.SetInt("_IsEdgeX", 1) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader18 = this._TerrainTextureUploadShader

		        _TerrainTextureUploadShader18.SetInt("_CornerIndex", local10) //(String name, Int32 val)
		        UnityEngine.ComputeShader _TerrainTextureUploadShader19 = this._TerrainTextureUploadShader

		        _TerrainTextureUploadShader19.Dispatch(1, local10, 1, local96) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		        local10 += 1

		        INSN_182A2B11F:
		        System.String[] local97 = new System.String[6]

		        if ("Invalid Length - Control " == 0)
                    goto INSN_182A2B167
                endif

		        if ("Invalid Length - Control " == 0)
                    goto INSN_182A2B320
                endif

		        INSN_182A2B167:
		        local97[0] = "Invalid Length - Control "
		        System.Int32 m_Length2 = weightValues.m_Length

		        System.String string = .ToString()

		        if (string == 0)
                    goto INSN_182A2B1B3
                endif

		        if (string == 0)
                    goto INSN_182A2B340
                endif

		        INSN_182A2B1B3:
		        local97[1] = string

		        if (", Index " == 0)
                    goto INSN_182A2B1F7
                endif

		        if (", Index " == 0)
                    goto INSN_182A2B360
                endif

		        INSN_182A2B1F7:
		        local97[2] = ", Index "
		        System.Int32 m_Length3 = indexValues.m_Length

		        System.String string2 = .ToString()

		        if (string2 == 0)
                    goto INSN_182A2B244
                endif

		        if (string2 == 0)
                    goto INSN_182A2B380
                endif

		        INSN_182A2B244:
		        local97[3] = string2

		        if (", Expected " == 0)
                    goto INSN_182A2B288
                endif

		        if (", Expected " == 0)
                    goto INSN_182A2B3A0
                endif

		        INSN_182A2B288:
		        local97[4] = ", Expected "

		        System.String string3 = .ToString()

		        if (string3 == 0)
                    goto INSN_182A2B2CD
                endif

		        if (string3 == 0)
                    goto INSN_182A2B3C0
                endif

		        INSN_182A2B2CD:
		        local97[5] = string3

		        System.String string4 = System.String.Concat(local97) //(String[] values)
		        throw new System.NullReferenceException()

		        INSN_182A2B320:

		        INSN_182A2B340:

		        INSN_182A2B360:

		        INSN_182A2B380:

		        INSN_182A2B3A0:

		        INSN_182A2B3C0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void UpdateChunkHeightMap(ProjectM.Terrain.TerrainChunk terrainChunk, Unity.Collections.NativeArray`1<System.UInt16> compressedHeightValues)

		System.Boolean isValid = this.IsValid

		if (isValid != False)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		        System.Int32 m_Length = this._HeightMapData.m_Length

		        if ( == m_Length)
		            Unity.Collections.NativeArray`1<System.Byte> _HeightMapData = this._HeightMapData

		            Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.SurfaceTextureManager/UpdateHeightTextureJob>()
		            UnityEngine.Texture2DArray _HeightMaps = this._HeightMaps
		            Unity.Collections.NativeArray`1<System.Byte> _HeightMapData2 = this._HeightMapData
		            ulong local12 = 0

		            _HeightMaps.SetPixelData<System.Byte>(_HeightMapData2, local12, local4, local14) //(NativeArray`1 data, Int32 mipLevel, Int32 element, Int32 sourceDataStartIndex)
		            UnityEngine.Texture2DArray _HeightMaps2 = this._HeightMaps

		            _HeightMaps2.Apply()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.SurfaceAllocationState> UpdateChunkBindings(Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk> terrainChunksInCamera, System.Int32 currentFrame, Unity.Collections.Allocator resultAllocator)
		System.Int32 local4 = resultAllocator.value__
		ulong local5 = 0

		System.Int32 local6 = currentFrame.Length

		..ctor()
		ulong local7 = 0

		System.Boolean local8 = terrainChunksInCamera.IsValid

		if (local8 != False)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void DumpTextures()

		System.Boolean boolean = System.IO.Directory.Exists("c:\SurfaceTextures\") //(String path)

		if (boolean == False)

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory("c:\SurfaceTextures\") //(String path)
		endif
        
		UnityEngine.Texture2D _ChunkMappingTexture = this._ChunkMappingTexture
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_ChunkMappingTexture, local7) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_182A29282
        endif

		System.String string = System.IO.Path.Combine("c:\SurfaceTextures\", "ChunkMappingTexture.png") //(String path1, String path2)

		System.Boolean boolean3 = System.IO.File.Exists(string) //(String path)

		if (boolean3 == False)
            goto INSN_182A29267
        endif

		System.IO.File.Delete(string) //(String path)

		INSN_182A29267:
		UnityEngine.Texture2D _ChunkMappingTexture2 = this._ChunkMappingTexture

		System.Byte[] byteArray = UnityEngine.ImageConversion.EncodeToPNG(_ChunkMappingTexture2) //(Texture2D tex)

		System.IO.File.WriteAllBytes(string, byteArray) //(String path, Byte[] bytes)

		INSN_182A29282:

		UnityEngine.Debug.LogError("_ChunkMappingTexture == null") //(Object message)
		UnityEngine.Texture2DArray _HeightMaps = this._HeightMaps

		ProjectM.Terrain.SurfaceTextureManager.<DumpTextures>g__EncodeTextureArrayToPng|38_0("HeightMaps", _HeightMaps) //(String prefix, Texture2DArray texture2DArray)
		SurfacePalette _SurfacePalette = this._SurfacePalette
		ulong local22 = 0

		if (_SurfacePalette == 0)
            goto INSN_182A292D2
        endif

		INSN_182A292D2:

		ProjectM.Terrain.SurfaceTextureManager.<DumpTextures>g__EncodeTextureArrayToPng|38_0("BaseMapArray", local22) //(String prefix, Texture2DArray texture2DArray)
		SurfacePalette _SurfacePalette2 = this._SurfacePalette

		if (_SurfacePalette2 == 0)
            goto INSN_182A292F3
        endif

		INSN_182A292F3:

		ProjectM.Terrain.SurfaceTextureManager.<DumpTextures>g__EncodeTextureArrayToPng|38_0("MaskMapArray", local22) //(String prefix, Texture2DArray texture2DArray)
		SurfacePalette _SurfacePalette3 = this._SurfacePalette

		if (_SurfacePalette3 == 0)
            goto INSN_182A29312
        endif
		UnityEngine.Texture2DArray normalMapArray = _SurfacePalette3.NormalMapArray

		INSN_182A29312:

		ProjectM.Terrain.SurfaceTextureManager.<DumpTextures>g__EncodeTextureArrayToPng|38_0("NormalMapArray", normalMapArray) //(String prefix, Texture2DArray texture2DArray)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager
	static System.Void <DumpTextures>g__EncodeTextureArrayToPng|38_0(System.String prefix, UnityEngine.Texture2DArray texture2DArray)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(texture2DArray, local3) //(Object x, Object y)

		if (boolean != False)

		    System.String string = System.String.Concat(prefix, " == null") //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		ulong local8 = 0

		UnityEngine.Color32[] pixels32 = texture2DArray.GetPixels32(local8) //(Int32 arrayElement)

		System.Int32 width = texture2DArray.width

		System.Int32 height = texture2DArray.height
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(width, height, 5, local8, local14) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)

		texture2D.SetPixels32(pixels32) //(Color32[] colors)

		System.String string2 = System.String.Format("{0}_{1}.png", prefix, local16) //(String format, Object arg0, Object arg1)

		System.String string3 = System.IO.Path.Combine("c:\SurfaceTextures\", string2) //(String path1, String path2)

		System.Boolean boolean2 = System.IO.File.Exists(string3) //(String path)

		if (boolean2 != False)

		    System.IO.File.Delete(string3) //(String path)
		endif
        

		System.Byte[] byteArray = UnityEngine.ImageConversion.EncodeToPNG(texture2D) //(Texture2D tex)

		System.IO.File.WriteAllBytes(string3, byteArray) //(String path, Byte[] bytes)
		local8 += 1
		endwhile
    
		goto INSN_182A2A76E
    
		return

		INSN_182A2A76E:
		throw new System.NullReferenceException()


