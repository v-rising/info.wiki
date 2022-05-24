Type: PersistenceCompatibility


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static System.Boolean TryCreateHeader(Unity.Entities.World world, ProjectM.ApplicationType applicationType, System.String targetPath)
		. = 18446744073709551614
		System.Int32 local3 = applicationType.value__
		ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData = new ProjectM.Compatibility.PersistenceCompatibilityData()

		persistenceCompatibilityData..ctor()
		persistenceCompatibilityData.HeaderVersion = 3
		persistenceCompatibilityData.ApplicationType = local3

		ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection gameDataCollection = ProjectM.Compatibility.PersistenceCompatibility.TryCreateGameDataCollection()
		persistenceCompatibilityData.GameData = constant11

		ProjectM.Compatibility.PersistenceCompatibilityData/WorldData worldData = ProjectM.Compatibility.PersistenceCompatibility.TryCreateWorldData(world) //(World world)
		persistenceCompatibilityData.World = worldData
		ProjectM.ApplicationType applicationType = persistenceCompatibilityData.ApplicationType

		System.String string = System.String.Format("PersistenceCompatibility.TryCreateHeader - ApplicationType? {0}", applicationType) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		System.IO.StreamWriter streamWriter = System.IO.File.CreateText(targetPath) //(String path)

		System.IO.Stream baseStream = streamWriter.BaseStream
		System.IO.BinaryWriter binaryWriter = new System.IO.BinaryWriter()

		binaryWriter..ctor(baseStream) //(Stream output)
		System.Int32 headerVersion = persistenceCompatibilityData.HeaderVersion

		binaryWriter.Write(headerVersion) //(Int32 value)

		binaryWriter.Write()

		ProjectM.Compatibility.PersistenceCompatibilityData.SerializeGameDataCollection()

		ProjectM.Compatibility.PersistenceCompatibilityData.SerializeWorldData()

		streamWriter.Close()

		streamWriter.Dispose()
		 += 392
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.Debug.LogError(applicationType) //(Object message)
		ulong local28 = 0
		return local28
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData LoadHeader(System.Byte[] data)
		System.IO.MemoryStream memoryStream = new System.IO.MemoryStream()

		memoryStream..ctor(data) //(Byte[] buffer)

		ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData = ProjectM.Compatibility.PersistenceCompatibility.LoadHeader(memoryStream) //(Stream streamReader)
		return persistenceCompatibilityData



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData LoadHeader(System.String targetPath)

		System.IO.FileStream fileStream = System.IO.File.OpenRead(targetPath) //(String path)

		ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData = ProjectM.Compatibility.PersistenceCompatibility.LoadHeader(fileStream) //(Stream streamReader)
		return persistenceCompatibilityData



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData LoadHeader(System.IO.Stream streamReader)
		ulong local2 = 0
		System.IO.BinaryReader binaryReader = new System.IO.BinaryReader()

		binaryReader..ctor(streamReader) //(Stream input)
		ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData = new ProjectM.Compatibility.PersistenceCompatibilityData()

		persistenceCompatibilityData..ctor()

		System.Int32 int32 = binaryReader.ReadInt32()
		persistenceCompatibilityData.HeaderVersion = int32

		if (int32 == 3)

		    System.Int32 int322 = binaryReader.ReadInt32()
		    persistenceCompatibilityData.ApplicationType = int322

		    ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection gameDataCollection = ProjectM.Compatibility.PersistenceCompatibilityData.DeserializeGameDataCollection()
		    persistenceCompatibilityData.GameData = constant17

		    ProjectM.Compatibility.PersistenceCompatibilityData/WorldData worldData = ProjectM.Compatibility.PersistenceCompatibilityData.DeserializeWorldData(binaryReader) //(BinaryReader reader)
		    persistenceCompatibilityData.World = worldData
		else
		    persistenceCompatibilityData.ApplicationType = local2
		    ulong local15 = 0
		    persistenceCompatibilityData.GameData = local15
		    persistenceCompatibilityData.GameData.RequiredNonPersistentComponents = local15
		    persistenceCompatibilityData.GameData.Prefabs = local15
		    persistenceCompatibilityData.World = local15
		endif
        

		if (constant19 == 0)
            goto INSN_184B73153
        endif
		  = local15.

		[instruction error - managed method being called is null]

		INSN_184B73153:

		if (binaryReader == 0)
            goto INSN_184B7316B
        endif

		binaryReader.Close()

		INSN_184B7316B:

		if (constant20 != 0)
            goto INSN_184B7320B
        endif
		return persistenceCompatibilityData
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		System.Console.WriteLine()

		INSN_184B7320B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection TryCreateGameDataCollection(Unity.Entities.World world)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.PrefabCollectionSystem existingSystem = il2cppMethodInfo.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = existingSystem._PrefabGuidToNameMap
		System.Int32 4 = 4

		Unity.Collections.NativeBitArray excludedComponentTypes = ProjectM.Shared.PersistenceV2Utility.GetExcludedComponentTypes()
		System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		hashSet..ctor()

		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> prefabInformations = ProjectM.Compatibility.PersistenceCompatibility.GetPrefabInformations()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		dictionary..ctor()
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> dictionary2 = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		dictionary2..ctor()

		[instruction error - managed method being called is null]

		if (local2 < dictionary2)

		    [instruction error - managed method being called is null]

		    if (dictionary2 == 0)

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local2) //(Int32 typeIndex)
		        ulong local17 = 0
		        System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		        System.Int32 typeSize = typeInfo.TypeSize

		        System.String typeIdentifier = ProjectM.Compatibility.PersistenceCompatibility.GetTypeIdentifier(typeInfo) //(TypeInfo& typeInfo)

		        dictionary.set_Item()
		    endif
            
		    local2 += 1
		endif
        

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184B73668
        endif

		Unity.Entities.TypeManager/TypeInfo typeInfo2 = Unity.Entities.TypeManager.GetTypeInfo(local1) //(Int32 typeIndex)
		ulong local28 = 0
		System.UInt64 stableTypeHash2 = typeInfo2.StableTypeHash
		System.Int32 typeSize2 = typeInfo2.TypeSize

		System.String typeIdentifier2 = ProjectM.Compatibility.PersistenceCompatibility.GetTypeIdentifier(typeInfo2) //(TypeInfo& typeInfo)

		dictionary2.set_Item()

		INSN_184B73668:
		local2 += 1

		.Dispose()

		if (constant63 != 0)
            goto INSN_184B737B5
        endif

		if (local2 == 0)
            goto INSN_184B736DD
        endif
		System.Int32 -1 = 4294967295

		INSN_184B736DD:

		[instruction error - managed method being called is null]

		if (constant74 != 0)
            goto INSN_184B737C5
        endif
		return constant73
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184B737B5:
		throw new System.NullReferenceException()

		INSN_184B737C5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> GetPrefabInformations(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> prefabNameMap, Unity.Collections.NativeBitArray excludeComponentTypes, System.Collections.Generic.HashSet`1<System.Int32> nonPersistentRequiredComponents)
		ulong local5 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()

		System.Int32 length = .Length
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation>()

		dictionary..ctor(length) //(Int32 capacity)

		System.Int32 length2 = .Length

		if (length2 > 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean == False)
		    else

		        System.String string = .ToString()
		    endif
            

		    ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype persistentEntityArchetype = ProjectM.Compatibility.PersistenceCompatibility.CreateEntityArchetype()

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		    if (boolean2 != False)
                goto INSN_184B72CFB
            endif

		    INSN_184B72CFB:

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = world.GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length3 = .Length
		    ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype[] local31 = new ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype[length3]
		    ulong local32 = 0

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_184B72E09
            endif

		    Unity.Entities.LinkedEntityGroup item = .Item

		    ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype persistentEntityArchetype2 = ProjectM.Compatibility.PersistenceCompatibility.CreateEntityArchetype()
		    local32 += 2
		    local32 += local31
		    local32.m_value = constant54
		    local32 += 1

		    System.Int32 length5 = .Length

		    INSN_184B72E09:

		    local31.set_Item(dictionary, item) //(TKey key, TValue value)
		    local9 += 1
		    local9 += 4
		    local9 += 8

		    System.Int32 length6 = .Length
		endif
        
		return dictionary
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation CreateComponentInformation(System.Boolean persistent, Unity.Entities.TypeManager/TypeInfo& typeInfo)
		ulong local2 = 0

		System.String typeIdentifier = ProjectM.Compatibility.PersistenceCompatibility.GetTypeIdentifier()
		persistent.m_value = typeIdentifier
		return persistent



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static System.String GetTypeIdentifier(Unity.Entities.TypeManager/TypeInfo& typeInfo)

		System.Type type = typeInfo.Type

		if (type != 0)

		    System.String fullName = type.FullName

		    if (fullName != 0)
                goto INSN_184B72F34
            endif
		endif
        
		System.UInt64 stableTypeHash = typeInfo.StableTypeHash

		System.String string = .ToString()

		System.String string2 = System.String.Concat("UnknownType_", string) //(String str0, String str1)

		INSN_184B72F34:
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype CreateEntityArchetype(Unity.Entities.World world, Unity.Entities.Entity entity, Unity.Collections.NativeBitArray excludeComponentTypes, System.Collections.Generic.HashSet`1<System.Int32> nonPersistentRequiredComponents)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 80 = 80
		ulong local8 = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		while (local6 < )
		    Unity.Collections.LowLevel.Unsafe.UnsafeBitArray local15 = excludeComponentTypes.m_BitArray

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		    System.Int32 bufferCapacity = typeInfo.BufferCapacity
		    System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		    System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		    System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex
		    Unity.Collections.LowLevel.Unsafe.UnsafeBitArray local23 = excludeComponentTypes.m_BitArray

		    [instruction error - managed method being called is null]

		    if (typeInfo == 0)

		        System.String typeIdentifier = ProjectM.Compatibility.PersistenceCompatibility.GetTypeIdentifier()

		        list.Add(typeIdentifier) //(T item)
		        local6 += 1
		    endwhile
            
		    goto INSN_184B72945
            

		    System.String typeIdentifier2 = ProjectM.Compatibility.PersistenceCompatibility.GetTypeIdentifier()

		    list2.Add(typeIdentifier2) //(T item)
		    Unity.Collections.LowLevel.Unsafe.UnsafeBitArray local27 = excludeComponentTypes.m_BitArray

		    System.Boolean boolean = .Add(local27) //(T item)
		    local6 += 1

		    INSN_184B72945:

		    list.Sort()

		    list2.Sort()

		    System.String[] stringArray = list.ToArray()

		    System.String[] stringArray2 = list2.ToArray()
		    throw new System.MissingMethodException()

		    if (local31 != 0)
                goto INSN_184B72A3A
            endif
		    return constant46
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184B72A3A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibility
	static ProjectM.Compatibility.PersistenceCompatibilityData/WorldData TryCreateWorldData(Unity.Entities.World world)
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = existingSystem._TerrainChunkMetadatas
		System.Int32 3 = 3

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()
		Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.TerrainChunk,ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.TerrainChunk,ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData>()

		dictionary..ctor()

		System.Int32 length = .Length

		if (local3 < length)

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.
		    System.Collections.Generic.HashSet`1<ProjectM.AssetGuid> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.AssetGuid>()

		    hashSet..ctor()

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager

		    ProjectM.Terrain.ChunkRoadGraph componentData2 = .GetComponentData<ProjectM.Terrain.ChunkRoadGraph>()

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)

		        ProjectM.Terrain.ChunkRoadGraphBlob value = .Value

		        if (local3 < )

		            ProjectM.Terrain.ChunkRoadGraphBlob value2 = .Value

		            ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode item = .Item

		            System.Boolean boolean = hashSet.Add()
		            local3 += 1
		        endif
                

		        if ( == 1)
                    goto INSN_184B73E19
                endif

		        INSN_184B73E19:

		        dictionary.set_Item()
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (local35 != 0)
                goto INSN_184B73F3A
            endif
		    return dictionary
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184B73F3A:


