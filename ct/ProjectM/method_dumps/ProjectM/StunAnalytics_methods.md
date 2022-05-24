Type: StunAnalytics


	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Boolean get_Enabled()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.Boolean enableGameAnalytics = gameClient.EnableGameAnalytics
		return enableGameAnalytics
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.String get_Environment()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.String analyticsEnvironment = gameClient.AnalyticsEnvironment
		return analyticsEnvironment
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void Initialize()
		ulong local0 = 0

		System.Runtime.CompilerServices.AsyncVoidMethodBuilder asyncVoidMethodBuilder = System.Runtime.CompilerServices.AsyncVoidMethodBuilder.Create()
		System.Action m_defaultContextAction = asyncVoidMethodBuilder.m_coreState.m_defaultContextAction

		.Start<ProjectM.StunAnalytics/<Initialize>d__19>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Boolean OptOut()
		  = .
		ulong local1 = 0
		return local1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendUnlockProgressionEvent(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID unlockID)
		System.Int32 local2 = unlockID.GuidHash
		ulong local4 = 0

		Unity.Entities.World world = .World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = existingSystem._PrefabGuidToNameMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.StunAnalytics.TryGetCurrentChunkIdentifier()

		    if (boolean2 != False)
		        System.Collections.Generic.Dictionary`2<System.String,System.Object> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Object>()

		        dictionary..ctor()

		        System.String string = .ToString()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        ProjectM.StunAnalytics.SendEvent()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendAchievementEvent(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID achievement)
		System.Int32 local2 = achievement.GuidHash
		ulong local4 = 0

		Unity.Entities.World world = .World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = existingSystem._PrefabGuidToNameMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.StunAnalytics.TryGetCurrentChunkIdentifier()

		    if (boolean2 != False)
		        System.Collections.Generic.Dictionary`2<System.String,System.Object> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Object>()

		        dictionary..ctor()

		        System.String string = .ToString()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        ProjectM.StunAnalytics.SendEvent()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendVBloodKilledPlayerEvent(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID unitPrefabGuid)
		System.Int32 local2 = unitPrefabGuid.GuidHash

		ProjectM.StunAnalytics.SendVBloodKillEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendPlayerKilledVBloodEvent(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID unitPrefabGuid)
		System.Int32 local2 = unitPrefabGuid.GuidHash

		ProjectM.StunAnalytics.SendVBloodKillEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendPlayerKilledPlayerEvent(Unity.Entities.EntityManager entityManager, System.Boolean killed)

		System.Boolean boolean = ProjectM.StunAnalytics.TryGetCurrentChunkIdentifier()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.String,System.Object> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Object>()

		    dictionary..ctor()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    ProjectM.StunAnalytics.SendEvent(entityManager, "sls_player_killed_player", dictionary) //(EntityManager entityManager, String name, Dictionary`2 args)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendBuildingPlacedEvent(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID buildingPrefabGuid)
		System.Int32 local2 = buildingPrefabGuid.GuidHash
		ulong local4 = 0

		Unity.Entities.World world = .World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = existingSystem._PrefabGuidToNameMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.StunAnalytics.TryGetCurrentChunkIdentifier()

		    if (boolean2 != False)
		        System.Collections.Generic.Dictionary`2<System.String,System.Object> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Object>()

		        dictionary..ctor()

		        System.String string = .ToString()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        ProjectM.StunAnalytics.SendEvent()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendVBloodKillEvent(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID unitPrefabGuid, System.String eventId)
		System.Int32 local3 = unitPrefabGuid.GuidHash
		ulong local5 = 0

		Unity.Entities.World world = .World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = existingSystem._PrefabGuidToNameMap

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.String,System.Object> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Object>()

		    dictionary..ctor()

		    System.String string = .ToString()
		    throw new System.NullReferenceException()

		    ProjectM.StunAnalytics.SendEvent()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void SendEvent(Unity.Entities.EntityManager entityManager, System.String name, System.Collections.Generic.Dictionary`2<System.String,System.Object> args)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.StunAnalytics.TryGetGameMode(entityManager, local3) //(EntityManager entityManager, String& result)

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.StunAnalytics.TryGetCurrentPosition(entityManager, local3) //(EntityManager entityManager, float2& result)

		    if (boolean2 != False)
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        ulong local13 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		        if (gameClient.EnableGameAnalytics != local3)

		            if (local3 < local17)
		                local3 += local3
		                local3 += 1
		            endif
                    
		              = gameClient.
		        endif
                
		        return
		        entityManager += entityManager
		        boolean += 
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Void DebugLogEvent(System.String eventName, System.Collections.Generic.Dictionary`2<System.String,System.Object> args)
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.String string = System.String.Concat("Sending analytics event ", eventName, " { ") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string2 = System.String.Format("{0}: {1}, ", current, local3) //(String format, Object arg0, Object arg1)

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string2) //(String value)
		endif
        

		.Dispose()

		if (local19 != 0)
            goto INSN_182C20C53
        endif

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(" }") //(String value)

		System.String string3 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string3) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_182C20C53:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Boolean TryGetCurrentPosition(Unity.Entities.EntityManager entityManager, Unity.Mathematics.float2& result)

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.
		else
		    ulong local11 = 0
		    result.x = local11
		    ulong local12 = 0
		endif
        

		.Dispose()

		if (constant21 != 0)
            goto INSN_182C21F8F
        endif
		return local12

		INSN_182C21F8F:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Boolean TryGetCurrentChunkIdentifier(Unity.Entities.EntityManager entityManager, System.String& result)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.StunAnalytics.TryGetCurrentPosition()

		if (boolean != False)
		    ulong local5 = 0

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    Unity.Entities.World world = .World

		    ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = existingSystem._TerrainChunkMetadatas

		    System.String string = System.String.Format("{0}_{1}", existingSystem, existingSystem) //(String format, Object arg0, Object arg1)

		    System.Boolean boolean2 = .TryGetValue(terrainChunk, local2) //(TKey key, TValue& item)

		    if (boolean2 != False)

		        ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		          = componentData.
		          = componentData.
		        System.Byte byte0012 = componentData.ChunkName.bytes.offset0080.byte0012
		        System.Byte byte00122 = componentData.ChunkName.bytes.offset0096.byte0012
		        System.Byte byte0124 = componentData.ChunkName.bytes.byte0124

		        System.String string2 = System.String.Format("{0}_{1}", byte0124, string) //(String format, Object arg0, Object arg1)
		    else

		        System.String string3 = System.String.Concat("unknown_chunk_", string) //(String str0, String str1)
		    endif
            
		    result. = string3
		else
		    result. = local2
		    ulong local29 = 0
		endif
        
		return local29
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.Boolean TryGetGameMode(Unity.Entities.EntityManager entityManager, System.String& result)
		ulong local5 = 0

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()

		    System.String string = singleton.ToString()
		    local11 = singleton

		    System.String string2 = string.ToLower()
		    result. = string2
		else
		    result. = local5
		    ulong local16 = 0
		endif
        

		.Dispose()

		if (constant29 != 0)
            goto INSN_182C2215D
        endif
		return local16
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C2215D:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics
	static System.String GetChunkIdentifier(Unity.Entities.EntityManager entityManager, Unity.Mathematics.float2 position)
		ulong local2 = 0

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		Unity.Entities.World world = .World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = existingSystem._TerrainChunkMetadatas

		System.String string = System.String.Format("{0}_{1}", existingSystem, existingSystem) //(String format, Object arg0, Object arg1)

		System.Boolean boolean = .TryGetValue(terrainChunk, local2) //(TKey key, TValue& item)

		if (boolean != False)

		    ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.
		    System.Byte byte0012 = componentData.ChunkName.bytes.offset0080.byte0012
		    System.Byte byte00122 = componentData.ChunkName.bytes.offset0096.byte0012
		    System.Byte byte0124 = componentData.ChunkName.bytes.byte0124

		    System.String string2 = System.String.Format("{0}_{1}", byte0124, string) //(String format, Object arg0, Object arg1)
		    return string2
		endif
        

		System.String string3 = System.String.Concat("unknown_chunk_", string) //(String str0, String str1)
		throw new System.NullReferenceException()


