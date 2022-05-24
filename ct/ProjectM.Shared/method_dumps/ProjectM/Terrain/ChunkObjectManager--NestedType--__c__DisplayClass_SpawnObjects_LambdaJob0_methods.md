Type: <>c__DisplayClass_SpawnObjects_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	System.Void OriginalLambdaBody()
		ulong local2 = 0
		System.Int32 84 = 84
		System.Int32 84 = 84
		System.Int32 84 = 84

		System.Int32 length = this.Length

		if (length > 0)

		    T item = this.Item

		    System.Boolean boolean = .TryGetValue()

		    if (boolean == False)
                goto INSN_181CFA1DA
            endif
		      = boolean.
		    this.metadatas = constant46
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant46
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant46
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant46
		      = boolean.
		    this.metadatas = 
		      = boolean.
		      = boolean.
		    this.metadatas = constant46
		    this.metadatas = 
		    this.metadatas = boolean

		    [instruction error - managed method being called is null]
		      = boolean.
		      = boolean.
		      = boolean.

		    if (this.serverWasLoaded == False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            T item2 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .

		            System.Boolean boolean3 = .TryGetValue()

		            if (boolean3 == False)
                        goto INSN_181CF9BEA
                    endif

		            Unity.Entities.Entity entity = ProjectM.Terrain.ChunkObjectManager.InstantiateChunkObject()
		        endif
                

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_181CF9D59
                endif
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant64
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = 
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant64
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = 
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant64
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = 
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant64
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = 

		        if (boolean4 != False)
                    goto INSN_181CF9A54
                endif
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant65
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = 
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant65
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = 
		          = boolean4.
		        this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant65

		        System.Boolean boolean5 = .HasComponent(local2) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181CFA04C
                endif

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        ProjectM.NetherSpawnPositionMetadata/SpawnPosition item4 = .Item
		          = item4.
		        ulong local32 = 0

		        [instruction error - managed method being called is null]
		        ulong local33 = 0
		        ProjectM.PrefabGUID local34 = item4.SpawnPosGUID

		        System.Boolean boolean6 = ProjectM.PrefabGUID.op_Equality(local32, local34) //(PrefabGUID guid1, PrefabGUID guid2)

		        if (boolean6 != False)
                    goto INSN_181CF9D4E
                endif

		        System.Boolean boolean7 = .TryGetValue(local34, local33) //(TKey key, TValue& item)

		        if (boolean7 == False)
                    goto INSN_181CF9CC5
                endif

		        Unity.Entities.Entity entity2 = ProjectM.Terrain.ChunkObjectManager.InstantiateChunkObject()

		        INSN_181CF9BEA:

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.String string = System.String.Format("Failed to find prefab for ChunkWaypoint in chunk {0}, {1}", local40, local42) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    local2 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return

		INSN_181CF9CC5:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.String string2 = System.String.Format("Failed to find prefab for NetherSpawnPosition in chunk {0}, {1}", local48, local50) //(String format, Object arg0, Object arg1)
		ulong local53 = 0

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_181CF9D4E:
		 += 1

		INSN_181CF9D59:

		System.Boolean boolean8 = .HasComponent(local53) //(Entity entity)

		if (boolean8 == False)
            goto INSN_181CF9C77
        endif
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant110
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = 
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant110
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = 
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant110
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = 
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant110
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = 

		if (boolean8 != False)
            goto INSN_181CF9DA0
        endif
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant111
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = 
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant111
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = 
		  = boolean8.
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant111

		System.Boolean boolean9 = .HasComponent(local2) //(Entity entity)

		if (boolean9 == False)
            goto INSN_181CFA04C
        endif

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		ProjectM.ChunkScenePortalMetadata/Portal item6 = .Item
		  = item6.
		ulong local64 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabGUID local66 = item6.PortalGUID

		System.Boolean boolean10 = ProjectM.PrefabGUID.op_Equality(local64, local66) //(PrefabGUID guid1, PrefabGUID guid2)

		if (boolean10 != False)
            goto INSN_181CFA1C8
        endif

		System.Boolean boolean11 = .TryGetValue(local66, local2) //(TKey key, TValue& item)

		if (boolean11 == False)
            goto INSN_181CFA143
        endif

		System.Boolean boolean12 = .HasComponent(local2) //(Entity entity)

		if (boolean12 == False)
            goto INSN_181CFA0F5
        endif

		System.Int32 length3 = .Length

		if (length3 <= local2)
            goto INSN_181CFA078
        endif

		Unity.Entities.Entity entity3 = ProjectM.Terrain.ChunkObjectManager.InstantiateChunkObject()

		T item7 = .Item
		  = .

		T item8 = .Item
		  = .
		  = .

		.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local77 = 0

		INSN_181CFA04C:

		INSN_181CFA078:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.String string3 = System.String.Format("Couldn't find portal mapping for ChunkPortal {0} in chunk {1}, {2}.", local79, local81, local83) //(String format, Object arg0, Object arg1, Object arg2)

		INSN_181CFA0F5:

		System.UInt32 uInt32 = Unity.Collections.xxHash3.Read32LE(local2) //(Void* addr)

		System.Int32 int32 = ProjectM.ModifiableInt.op_Implicit(local2) //(ModifiableInt e)

		INSN_181CFA143:

		System.UInt32 uInt322 = Unity.Collections.xxHash3.Read32LE(local2) //(Void* addr)
		uInt32 = uInt322

		System.Int32 int322 = ProjectM.ModifiableInt.op_Implicit(local2) //(ModifiableInt e)

		System.String string4 = System.String.Format("Failed to find prefab for ChunkPortal in chunk {0}, {1}", uInt32, int322) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string4) //(Object message)

		INSN_181CFA1C8:
		local2 += 1

		INSN_181CFA1DA:

		UnityEngine.Debug.LogError("Portal Initialization Error - This should never happen. Poke Zec.") //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass17_0& displayClass)
		System.Boolean serverWasLoaded = displayClass.serverWasLoaded
		Unity.Entities.LookupCache m_Cache = displayClass.getChunkMetadata.m_Cache
		this.serverWasLoaded = serverWasLoaded
		this.entitiesToProcess = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> metadatas = displayClass.metadatas
		this.metadatas = metadatas
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> getChunkMetadata = displayClass.getChunkMetadata
		this.getChunkMetadata = getChunkMetadata
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> lookupMap = displayClass.lookupMap
		this.getChunkMetadata.m_Cache = m_Cache
		  = displayClass.
		this.lookupMap = lookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.TerrainChunkPortalBuffer> getTerrainPortals = displayClass.getTerrainPortals
		this.getTerrainPortals = getTerrainPortals
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getChunkPortal.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkPortal> getChunkPortal = displayClass.getChunkPortal
		this.getChunkPortal = getChunkPortal
		this.getChunkPortal.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass17_0& displayClass)
		System.Boolean serverWasLoaded = this.serverWasLoaded
		Unity.Entities.LookupCache m_Cache = this.getChunkMetadata.m_Cache
		displayClass.serverWasLoaded = serverWasLoaded
		displayClass.entitiesToProcess = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> metadatas = this.metadatas
		displayClass.metadatas = metadatas
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> getChunkMetadata = this.getChunkMetadata
		displayClass.getChunkMetadata = getChunkMetadata
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> lookupMap = this.lookupMap
		displayClass.getChunkMetadata.m_Cache = m_Cache
		  = this.
		displayClass.lookupMap = lookupMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.TerrainChunkPortalBuffer> getTerrainPortals = this.getTerrainPortals
		displayClass.getTerrainPortals = getTerrainPortals
		displayClass. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getChunkPortal.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkPortal> getChunkPortal = this.getChunkPortal
		displayClass.getChunkPortal = getChunkPortal
		displayClass.getChunkPortal.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.ChunkObjectManager componentSystem, ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass17_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypointMetadata> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ChunkWaypointMetadata>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ChunkWaypointMetadata_0 = constant13
		this._ComponentDataFromEntity_ChunkWaypointMetadata_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NetherSpawnPositionMetadata> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.NetherSpawnPositionMetadata>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1 = constant17
		this._ComponentDataFromEntity_NetherSpawnPositionMetadata_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkScenePortalMetadata> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ChunkScenePortalMetadata>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2 = constant19
		this._ComponentDataFromEntity_ChunkScenePortalMetadata_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0/ProjectM.Terrain.RunWithoutJobSystem_00000F4C$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


