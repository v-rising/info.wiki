Type: LoadPersistenceSystemV2


	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local2[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1849EB0F9
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._LoadedFromSaveDataQuery = constant25

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

		base.RequireSingletonForUpdate<ProjectM.ServerRuntimeSettings>()

		base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()
		return
		throw new System.NullReferenceException()

		INSN_1849EB0F9:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local5 = 0
		ulong local6 = 0

		if (this._Initialized == local6)

		    ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		    System.Int32 8 = 8
		      = singleton.

		    if (this._Initialized == local6)

		        if ( == local5)
                    goto INSN_1849EC062
                endif
		        ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		        if (_TerrainManager == 0)
                    goto INSN_1849EC075
                endif

		        System.Boolean isWorldInitialized = _TerrainManager.IsWorldInitialized

		        if (isWorldInitialized == False)
                    goto INSN_1849EC075
                endif
		        System.Int32 _WaitSomeFramesBeforeInitOnStartup = this._WaitSomeFramesBeforeInitOnStartup
		        this._Initialized = True

		        System.String string = .ToString()

		        T value = .Value
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        if (_WaitSomeFramesBeforeInitOnStartup != 0)
                    goto INSN_1849EB492
                endif

		        System.String string2 = .ToString()

		        System.String combinedFullSavePath = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath(string, string2) //(String saveDirectoryPath, String saveName)

		        System.Boolean boolean = System.IO.File.Exists(combinedFullSavePath) //(String path)

		        if (boolean != False)
                    goto INSN_1849EC02E
                endif

		        Unity.Entities.World world = base.World
		        System.String Name = world.<Name>k__BackingField

		        System.Boolean boolean2 = System.String.op_Inequality(Name, "PersistenceTest") //(String a, String b)

		        if (boolean2 == False)
                    goto INSN_1849EB581
                endif

		        System.String string3 = System.String.Concat("PersistenceV2 - Loading save at ", combinedFullSavePath, ".") //(String str0, String str1, String str2)

		        UnityEngine.Debug.Log(string3) //(Object message)

		        INSN_1849EB581:
		        System.Int32 2 = 2

		        this.SetLoadState(2) //(State loadState)

		        System.Boolean boolean3 = System.IO.Directory.Exists(combinedFullSavePath) //(String path)

		        if (boolean3 == False)
                    goto INSN_1849EBFDA
                endif
		        ulong local37 = 0

		        ProjectM.PersistenceVersion orLoadPersistenceVersion = GameVersionUtils.GetOrLoadPersistenceVersion()

		        System.String string4 = System.IO.Path.Combine(combinedFullSavePath, "Header.save") //(String path1, String path2)

		        System.Boolean boolean4 = ProjectM.LoadPersistenceSystemV2.TryReadHeaderMetadata(string4, local6, local2) //(String headerPath, PersistenceHeaderMetadata& headerMetadata, NetBufferIn& headerBuffer)

		        if (boolean4 == False)
                    goto INSN_1849EBE1D
                endif

		        [instruction error - managed method being called is null]

		        if (boolean4 == False)
                    goto INSN_1849EBE1D
                endif

		        if ( == constant82)
                    goto INSN_1849EB7F0
                endif
		        System.Int64 local44 = 5
		        System.String[] local45 = new System.String[5]
		        local45[0] = "PersistenceV2.Load - The save was made using conversion method "

		        System.String string5 = local46.ToString()
		        local48 = local46
		        local45[1] = string5
		        local45[2] = " but we're currently running with "

		        System.String string6 = local48.ToString()
		        local50 = local48
		        local45[3] = string6
		        local45[4] = ". The save will likely fail to load due to this."

		        System.String string7 = System.String.Concat(local45) //(String[] values)

		        UnityEngine.Debug.LogWarning(string7) //(Object message)

		        INSN_1849EB7F0:

		        if (local6 == string7)
                    goto INSN_1849EB9FC
                endif
		        System.Int64 local56 = 5
		        System.String[] local57 = new System.String[5]
		        local57[0] = "PersistenceV2.Load - The save was made using ApplicationType "

		        System.String string8 = local57.ToString()
		        local59 = local57
		        local57[1] = string8
		        local57[2] = " but we're currently running with "

		        System.String string9 = local59.ToString()
		        local63 = local59
		        local57[3] = string9
		        local57[4] = ". The save will likely fail to load due to this."

		        System.String string10 = System.String.Concat(local57) //(String[] values)

		        UnityEngine.Debug.LogWarning(string10) //(Object message)

		        INSN_1849EB9FC:

		        ProjectM.DeserializationJobData/HeaderData headerData = ProjectM.LoadPersistenceSystemV2.DeserializeHeader(local6, local2, local5) //(PersistenceHeaderMetadata headerMetadata, NetBufferIn headerBuffer, Dictionary`2& oldTypeIndexToNewTypeIndex)

		        Unity.Entities.World world2 = base.World
		        System.String Name2 = world2.<Name>k__BackingField

		        System.Boolean boolean5 = System.String.op_Inequality(Name2, "PersistenceTest") //(String a, String b)

		        if (boolean5 == False)
                    goto INSN_1849EBAFE
                endif
		        System.Collections.Generic.List`1<ProjectM.PersistentComponentMetadata> persistentComponents = headerData.PersistentComponents
		        System.Int32 _size = persistentComponents._size

		        System.String string11 = .ToString()

		        System.String string12 = System.String.Concat("PersistenceV2 - Deserialized Header. Persistent Component Types: ", string11) //(String str0, String str1)

		        UnityEngine.Debug.Log(string12) //(Object message)

		        INSN_1849EBAFE:
		        ulong local81 = 0

		        ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		        if (gameDataSettings.ConversionMethod == 1)
                    goto INSN_1849EC178
                endif

		        this.DeserializeWorldData()
		        ProjectM.DeserializationJobData deserializationJobData = new ProjectM.DeserializationJobData()

		        deserializationJobData..ctor(headerData, local5) //(HeaderData header, Dictionary`2 oldTypeIndexToNewTypeIndex)

		        System.String[] files = System.IO.Directory.GetFiles(combinedFullSavePath, "*.save") //(String path, String searchPattern)

		        if (local5 < files.Length)
		            System.String string13 = files[local5]

		            System.String fileNameWithoutExtension = System.IO.Path.GetFileNameWithoutExtension(string13) //(String path)

		            System.Boolean boolean6 = System.String.Equals(fileNameWithoutExtension, "Header") //(String a, String b)

		            if (boolean6 == False)

		                System.String fileNameWithoutExtension2 = System.IO.Path.GetFileNameWithoutExtension(string13) //(String path)

		                System.Boolean boolean7 = System.String.Equals(fileNameWithoutExtension2, "WorldData") //(String a, String b)

		                if (boolean7 == False)

		                    System.String fileNameWithoutExtension3 = System.IO.Path.GetFileNameWithoutExtension(string13) //(String path)

		                    System.Boolean boolean8 = System.String.Equals(fileNameWithoutExtension3, "Systems") //(String a, String b)

		                    if (boolean8 == False)

		                        this.DeserializeLoadFile(string13, deserializationJobData) //(String loadPath, DeserializationJobData deserializationJobData)
		                    endif
                            
		                    local5 += 1
		                endwhile
                        
		                goto INSN_1849EC15E
                        

		                this.SetupOldToNewEntityRemappingHashMap()
		                Unity.Collections.NativeArray`1<System.Int32> oldExistingVersionsByEntityIndex = headerData.OldExistingVersionsByEntityIndex

		                this.RemapEntities()

		                this.CopyDataFromPrefabs(deserializationJobData) //(DeserializationJobData jobData)
		                Unity.Collections.NativeArray`1<System.Int32> oldExistingVersionsByEntityIndex2 = headerData.OldExistingVersionsByEntityIndex

		                this.RemapAIBlackboards(local6, oldExistingVersionsByEntityIndex2) //(NativeHashMap`2 fromOldToNewEntity, NativeArray`1 oldExistingVersionsByEntityIndex)

		                this.DeserializeSystemData(combinedFullSavePath) //(String loadPathDirectory)

		                .Dispose()

		                .Dispose()
		                System.Int32 4 = 4

		                this.SetLoadState(4) //(State loadState)
		                local5 += 1
		                ulong local112 = 0

		                if (deserializationJobData == 0)
                            goto INSN_1849EBDE7
                        endif

		                INSN_1849EBDE7:

		                if (local5 != 0)
                            goto INSN_1849EC164
                        endif

		                if (local5 == 0)
                            goto INSN_1849EBE09
                        endif
		                System.Int32 -1 = 4294967295

		                INSN_1849EBE09:

		                INSN_1849EBE1D:

		                System.String string14 = System.String.Format("PersistenceV2 - Not loading save file at '{0}'. Saved PersistenceVersion ({1}) of SaveFile does not match current current PersistenceVersion ({2})", combinedFullSavePath, local116, local116) //(String format, Object arg0, Object arg1, Object arg2)

		                UnityEngine.Debug.LogError(string14) //(Object message)
		                System.Int32 8 = 8

		                this.SetLoadState(8) //(State loadState)

		                System.String string15 = local5.ToString()

		                System.String string16 = System.String.Concat("PersistenceV2 - Load Persistence Failed: ", string15) //(String str0, String str1)

		                UnityEngine.Debug.LogError(string16) //(Object message)
		                System.Int32 8 = 8

		                .SetLoadState(8) //(State loadState)

		                System.Boolean isCreated = .IsCreated

		                if (isCreated == False)
                            goto INSN_1849EBFCC
                        endif
		                throw new System.MissingMethodException()

		                INSN_1849EBFCC:

		                if (local5 != 0)
                            goto INSN_1849EC197
                        endif

		                INSN_1849EBFDA:
		                System.Int32 8 = 8

		                this.SetLoadState(8) //(State loadState)

		                System.String string17 = System.String.Concat("PersistenceV2 - Target path for loading persistence not found. Path: ", combinedFullSavePath, "!") //(String str0, String str1, String str2)

		                UnityEngine.Debug.LogError(string17) //(Object message)

		                INSN_1849EC02E:

		                UnityEngine.Debug.LogError("PersistenceV2 - Detected file target for loading persistence, PersistenceV2 is skipping load, expecting V1 to handle load!") //(Object message)
		                this._WaitSomeFramesBeforeInitOnStartup = string17

		                INSN_1849EC062:
		                this._Initialized = True
		                System.Int32 4 = 4

		                this.SetLoadState(4) //(State loadState)
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1849EC15E:
		            throw new System.NullReferenceException()

		            INSN_1849EC164:
		            ulong local167 = 0
		            throw new System.NullReferenceException()

		            INSN_1849EC178:

		            this.ConvertReferredPrefabsOnDemand(local167) //(HeaderData header)
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1849EC197:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void ConvertReferredPrefabsOnDemand(ProjectM.DeserializationJobData/HeaderData header)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("Persistence Convert-on-demand outside of editor") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void ResetLoadedPersistenceForTest()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local6 = new Unity.Entities.EntityQueryDesc[0]
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LoadedFromPersistenceTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local7) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1849EDA7E
            endif
		endif
        
		local6[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.DestroyEntity()
		this._Initialized = False

		.Dispose()

		if (constant28 != 0)
            goto INSN_1849EDA9E
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_1849EDA7E:

		INSN_1849EDA9E:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void SetLoadState(ProjectM.ServerStartupState/State loadState)
		System.Int32 local2 = loadState.value__

		ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		  = singleton.

		.SetSingleton<ProjectM.ServerRuntimeSettings>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	static System.Boolean TryReadHeaderMetadata(System.String headerPath, ProjectM.PersistenceHeaderMetadata& headerMetadata, Stunlock.Network.NetBufferIn& headerBuffer)
		ulong local3 = 0

		System.Byte[] byteArray = System.IO.File.ReadAllBytes(headerPath) //(String path)

		..ctor()
		System.Int32 length = byteArray.Length
		ulong local7 = 0
		ulong local8 = 0

		..ctor(local3, length, local8) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)
		headerBuffer.m_data = local7

		ProjectM.PersistenceHeaderMetadata/DeserializationResult deserializationResult = ProjectM.PersistenceHeaderMetadata.Deserialize(headerBuffer, headerMetadata) //(NetBufferIn& headerBuffer, PersistenceHeaderMetadata& data)

		if (deserializationResult == 0)
		    return True
		endif
        

		if (deserializationResult != 1)
            goto INSN_1849EEBAB
        endif

		System.String string = System.String.Format("PersistenceV2.TryReadHeaderMetadata - Invalid Serialization Format Version for persistence. Current: {0}, Serialized: {1}", local12, local12) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local17 = 0

		INSN_1849EEBAB:

		System.String string2 = System.String.Format("PersistenceV2.TryReadHeaderMetadata - Unknown error: {0}", local18) //(String format, Object arg0)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	static ProjectM.DeserializationJobData/HeaderData DeserializeHeader(ProjectM.PersistenceHeaderMetadata headerMetadata, Stunlock.Network.NetBufferIn headerBuffer, System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>& oldTypeIndexToNewTypeIndex)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary..ctor()
		oldTypeIndexToNewTypeIndex.buckets = dictionary
		ProjectM.DeserializationJobData/HeaderData headerData = new ProjectM.DeserializationJobData/HeaderData()

		headerData..ctor()
		headerData.HeaderMetadata = constant40
		ProjectM.PrefabConversionMethod prefabConversionMethod = headerMetadata.PrefabConversionMethod
		headerData.HeaderMetadata.PrefabConversionMethod = prefabConversionMethod
		System.Collections.Generic.List`1<ProjectM.PersistentComponentMetadata> list = new System.Collections.Generic.List`1<ProjectM.PersistentComponentMetadata>()

		list..ctor()
		headerData.PersistentComponents = list
		System.Collections.Generic.List`1<ProjectM.RequiredComponentMetadata> list2 = new System.Collections.Generic.List`1<ProjectM.RequiredComponentMetadata>()

		list2..ctor()
		headerData.RequiredComponents = list2
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData>()

		dictionary2..ctor()
		headerData.OldPrefabEntities = dictionary2
		System.Int32 s_TypeCount = Unity.Entities.TypeManager.s_TypeCount
		ulong local15 = 0
		System.Int32 1 = 1
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		headerData.ExcludedComponentTypes = local15

		[instruction error - managed method being called is null]
		System.Int64 local17 = 1
		ulong local18 = 0

		.SetBits(local18, local17, local15) //(Int32 pos, Boolean value, Int32 numBits)

		System.Int32 int32 = headerBuffer.ReadInt32()

		if (int32 > 0)

		    System.Int32 int322 = headerBuffer.ReadInt32()

		    System.Int32 int323 = headerBuffer.ReadInt32()

		    System.Int32 int324 = headerBuffer.ReadInt32()
		    ulong local27 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (int324 != 0)

		        System.String string = System.String.Format("ENTITY NULL {0}", int324) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    System.Collections.Generic.List`1<Unity.Entities.Entity> list3 = new System.Collections.Generic.List`1<Unity.Entities.Entity>()

		    list3..ctor()

		    System.Int32 int325 = headerBuffer.ReadInt32()

		    if (int325 <= 0)
                goto INSN_1849E8ABF
            endif

		    System.Int32 int326 = headerBuffer.ReadInt32()

		    System.Int32 int327 = headerBuffer.ReadInt32()
		    ulong local39 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet

		    [instruction error - managed method being called is null]

		    if (workingSet == constant82)
                goto INSN_1849E8A91
            endif

		    System.String string2 = System.String.Format("LINEKDENTITY {0} NULL {1}", local42, local42) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_1849E8A91:

		    list3.Add()
		    local4 += 1

		    INSN_1849E8ABF:
		    System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData> oldPrefabEntities = headerData.OldPrefabEntities
		    int326 = int322

		    oldPrefabEntities.set_Item()
		    local4 += 1
		endif
        

		Unity.Collections.NativeBitArray componentsToRemoveFromArchetype = ProjectM.Shared.PersistenceV2Utility.GetComponentsToRemoveFromArchetype()
		ulong local52 = 0

		System.Collections.Generic.Dictionary`2<Unity.Collections.FixedString512,System.Int32> dictionary3 = ProjectM.LoadPersistenceSystemV2.BuildComponentNameLookup()

		System.Int32 int328 = headerBuffer.ReadInt32()

		while (local4 < int328)

		    ProjectM.PersistentComponentMetadata persistentComponentMetadata = ProjectM.PersistentComponentMetadata.Deserialize(local4) //(NetBufferIn& netBuffer)
		    System.Collections.Generic.List`1<ProjectM.PersistentComponentMetadata> persistentComponents = headerData.PersistentComponents

		    persistentComponents.Add()
		    local4 += 1
		endwhile
        
		System.Collections.Generic.Dictionary`2<System.Int32,Unity.Collections.FixedString512> dictionary4 = new System.Collections.Generic.Dictionary`2<System.Int32,Unity.Collections.FixedString512>()

		dictionary4..ctor()

		System.Int32 int329 = headerBuffer.ReadInt32()
		ulong local63 = 0

		while (local63 < int329)

		    ProjectM.RequiredComponentMetadata requiredComponentMetadata = ProjectM.RequiredComponentMetadata.Deserialize()
		      = requiredComponentMetadata.
		      = requiredComponentMetadata.
		      = requiredComponentMetadata.
		      = requiredComponentMetadata.
		      = requiredComponentMetadata.
		      = requiredComponentMetadata.
		      = requiredComponentMetadata.

		    while (local63 == int329)
		        System.Collections.Generic.List`1<ProjectM.RequiredComponentMetadata> requiredComponents = headerData.RequiredComponents
		          = requiredComponentMetadata.
		          = requiredComponentMetadata.
		          = requiredComponentMetadata.
		          = requiredComponentMetadata.
		          = requiredComponentMetadata.
		          = requiredComponentMetadata.
		          = requiredComponentMetadata.

		        if (requiredComponents == 0)

		            requiredComponents.Add()

		            if (dictionary3 != 0)
                        goto INSN_1849E8D10
                    endif

		            System.Boolean boolean = dictionary3.TryGetValue()

		            if (boolean == False)
                        goto INSN_1849E8E42
                    endif
		            throw new System.NullReferenceException()

		            if (dictionary4 != 0)
                        goto INSN_1849E8DD0
                    endif
		            local63 += 1
		        endwhile
                
		        goto INSN_1849E8F38
                

		        if (dictionary4 != 0)
                    goto INSN_1849E8E60
                endif

		        if (dictionary4 == 0)
                    goto INSN_1849E923B
                endif

		        INSN_1849E8F38:
		        System.Collections.Generic.List`1<ProjectM.PersistentComponentMetadata> persistentComponents2 = headerData.PersistentComponents

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		        T current = enumerator.current

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_1849E9158
                endif

		        System.Boolean boolean3 = dictionary4.TryGetValue()

		        System.Boolean boolean4 = dictionary4.TryGetValue(local63, local4) //(TKey key, TValue& value)

		        if (boolean4 == False)
                    goto INSN_1849E90E8
                endif

		        if (local4 == -1)
                    goto INSN_1849E90E8
                endif

		        [instruction error - managed method being called is null]

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local4) //(Int32 typeIndex)

		        if (typeInfo.TypeSize == local63)
                    goto INSN_1849E8F80
                endif

		        if (typeInfo.TypeSize == local63)
                    goto INSN_1849E92BE
                endif

		        INSN_1849E90E8:

		        if (typeInfo.TypeSize == local63)
                    goto INSN_1849E93A6
                endif

		        INSN_1849E9158:
		        local4 += 1

		        .Dispose()

		        if (constant170 != 0)
                    goto INSN_1849E9469
                endif

		        if (local4 == 0)
                    goto INSN_1849E91B7
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1849E91B7:

		        [instruction error - managed method being called is null]

		        if (constant177 != 0)
                    goto INSN_1849E9479
                endif
		        return headerData
		        throw new System.NullReferenceException()

		        INSN_1849E923B:

		        System.String string3 = System.String.Format()
		        System.Exception exception = new System.Exception()

		        exception..ctor(string3) //(String message)
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1849E92BE:

		        System.String string4 = System.String.Format()
		        System.Exception exception2 = new System.Exception()

		        exception2..ctor(string4) //(String message)

		        INSN_1849E93A6:

		        System.String string5 = System.String.Format()
		        System.Exception exception3 = new System.Exception()

		        exception3..ctor(string5) //(String message)
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1849E9469:
		        throw new System.NullReferenceException()

		        INSN_1849E9479:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	static System.Collections.Generic.Dictionary`2<Unity.Collections.FixedString512,System.Int32> BuildComponentNameLookup()
		System.Collections.Generic.Dictionary`2<Unity.Collections.FixedString512,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Collections.FixedString512,System.Int32>()

		dictionary..ctor()
		ulong local3 = 0

		Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local3) //(Int32 typeIndex)

		System.Type type = typeInfo.Type

		if (type != 0)

		    System.String fullName = type.FullName

		    if (fullName != 0)
                goto INSN_1849E6412
            endif
		endif
        
		System.UInt64 stableTypeHash = typeInfo.StableTypeHash

		System.String string = System.String.Format("UNKNOWN_{0}", stableTypeHash) //(String format, Object arg0)

		INSN_1849E6412:

		..ctor(string) //(String source)

		if (dictionary != 0)
            goto INSN_1849E6440
        endif
		local3 += 1
		return dictionary
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void DeserializeLoadFile(System.String loadPath, ProjectM.DeserializationJobData deserializationJobData)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		System.Byte[] byteArray = System.IO.File.ReadAllBytes(loadPath) //(String path)
		System.Int32 3 = 3

		..ctor()
		System.Int32 length = byteArray.Length
		ulong local10 = 0
		ulong local11 = 0

		..ctor(local4, length, local11) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<Unity.Entities.Entity>(local10) //(NativeArray`1 nativeArray)

		if ( < length)
		    ProjectM.DeserializationJobData/DeserializedArchetype deserializedArchetype = new ProjectM.DeserializationJobData/DeserializedArchetype()

		    deserializedArchetype..ctor()
		    System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype> archetypes = deserializationJobData.Archetypes

		    archetypes.Add(deserializedArchetype) //(T item)

		    [instruction error - managed method being called is null]
		    ulong local17 = 0

		    if (local17 < deserializedArchetype)

		        [instruction error - managed method being called is null]
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> oldTypeIndexToNewTypeIndex = deserializationJobData.OldTypeIndexToNewTypeIndex

		        System.Boolean boolean = oldTypeIndexToNewTypeIndex.TryGetValue()

		        if (boolean == False)
                    goto INSN_1849EA225
                endif

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex(local4) //(Int32 typeIndex)

		        .Add()
		        local17 += 1
		    endif
            

		    System.Boolean boolean2 = .ReadBoolean()

		    System.Boolean boolean3 = .ReadBoolean()

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.CompositeScale>()
		    System.Collections.Generic.List`1<Unity.Entities.ComponentType> list = new System.Collections.Generic.List`1<Unity.Entities.ComponentType>()

		    list..ctor()

		    Unity.Entities.ComponentType[] componentTypeArray = .ToArray()

		    list.AddRange(componentTypeArray) //(IEnumerable`1 collection)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LoadedTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    list.Add(componentType6) //(T item)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.ComponentType[] componentTypeArray2 = list.ToArray()

		    Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(componentTypeArray2) //(ComponentType[] types)

		    [instruction error - managed method being called is null]
		    ulong local42 = 0

		    if (local42 >= )
                goto INSN_1849EA195
            endif

		    [instruction error - managed method being called is null]

		    ..ctor()

		    System.Void* unsafePtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<Unity.Entities.Entity>(local4) //(NativeArray`1 nativeArray)

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Entity>()
		    System.Int32 local48 = int32 * local42

		    .ReadBytes(unsafePtr2, local48) //(Void* data, Int32 bytesToRead)
		    ulong local50 = 0

		    ..ctor()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .CreateEntity(entityArchetype, local50) //(EntityArchetype archetype, NativeArray`1 entities)

		    .AddRange(local4) //(NativeArray`1 elements)

		    .AddRange(local50) //(NativeArray`1 elements)
		    ulong local56 = 0

		    while (local56 < )
		        throw new System.NullReferenceException()
		         += 16

		        System.Boolean boolean4 = .TryAdd(local4, local50) //(TKey key, TValue item)

		        if (boolean4 == False)

		            System.String string = System.String.Format("PersistenceV2 - Multiple deserialized entities with identical old entity id's? Entity id: {0}", local4) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local56 += 1
		    endwhile
            
		    ulong local63 = 0

		    System.Int32 length2 = .Length

		    if (local63 >= length2)
                goto INSN_1849EA001
            endif

		    Unity.Entities.ComponentType item = .Item
		     += 48
		    System.Int32 local67 = item.TypeIndex

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_1849E9FF9
            endif

		    if ( == item)
                goto INSN_1849E9D4F
            endif

		    if (item == componentType2)
                goto INSN_1849E9FF9
            endif

		    INSN_1849E9D4F:

		    if ( == 0)
                goto INSN_1849E9D6F
            endif

		    if (item == componentType3)
                goto INSN_1849E9FF9
            endif

		    if (item == componentType4)
                goto INSN_1849E9FF9
            endif

		    if (item == componentType5)
                goto INSN_1849E9FF9
            endif

		    INSN_1849E9D6F:
		    System.Int32 local69 = item.TypeIndex

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local69) //(Int32 typeIndex)
		    System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		    System.Boolean isBuffer = Unity.Entities.TypeManager.IsBuffer()

		    if (isBuffer != False)
                goto INSN_1849E9F38
            endif

		    [instruction error - managed method being called is null]

		    if (isBuffer != False)
                goto INSN_1849E9FF9
            endif

		    [instruction error - managed method being called is null]

		    if (isBuffer != False)
                goto INSN_1849E9FF9
            endif
		    ulong local77 = 0

		    if (local77 >= local42)
                goto INSN_1849E9FF4
            endif

		    System.Int32 positionInBytes = .PositionInBytes

		    if (local71 == )
                goto INSN_1849E9EE0
            endif
		    System.Int32 local81 = item.TypeIndex

		    Unity.Entities.TypeManager/TypeInfo typeInfo2 = Unity.Entities.TypeManager.GetTypeInfo(local81) //(Int32 typeIndex)

		    System.Type type = typeInfo2.Type

		    System.String name = type.Name

		    System.String string2 = System.String.Concat("PersistenceV2 - Component ", name, " SizeInChunk and TypeSize doesn't match.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_1849E9EE0:

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    UnsafeEntityManagerUtility.SetComponentDataRaw()
		    local77 += 1

		    INSN_1849E9F38:
		    ulong local93 = 0

		    while (local93 < )

		        [instruction error - managed method being called is null]

		        System.Int32 positionInBytes2 = .PositionInBytes
		        positionInBytes = positionInBytes2

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        UnsafeEntityManagerUtility.SetBufferDataRaw()
		        local93 += 1
		    endwhile
            

		    INSN_1849E9FF4:

		    INSN_1849E9FF9:
		    local63 += 1

		    INSN_1849EA001:
		    local6 += 1
		    throw new System.MissingMethodException()

		    if (local5 != 0)
                goto INSN_1849EA31A
            endif

		    if (local6 == 0)
                goto INSN_1849EA0D6
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 0x41C)
                goto INSN_1849EA0D6
            endif

		    INSN_1849EA0D6:
		    throw new System.MissingMethodException()

		    if (local5 != 0)
                goto INSN_1849EA325
            endif

		    if (local6 == 0)
                goto INSN_1849EA187
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1849EA187:
		    local42 += 1

		    INSN_1849EA195:
		    local6 += 1

		    if (local6 == 0x2710)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (local5 != 0)
                goto INSN_1849EA349
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_1849EA225:

		    System.String string3 = System.String.Format("PersistenceV2 - Could not locate new TypeIndex for old TypeIndex {0}", local111) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Exception exception = new System.Exception()

		    exception..ctor(string3) //(String message)
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1849EA31A:

		    INSN_1849EA325:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1849EA349:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void RemapEntities(ProjectM.DeserializationJobData deserializationJobData, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> fromOldToNew, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> fromNewToOld, Unity.Collections.NativeArray`1<System.Int32> oldExistingVersionsByEntityIndex)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ProjectM.DeserializationJobData/HeaderData header = deserializationJobData.Header
		System.Collections.Generic.List`1<ProjectM.PersistentComponentMetadata> persistentComponents = header.PersistentComponents

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> oldTypeIndexToNewTypeIndex = deserializationJobData.OldTypeIndexToNewTypeIndex

		    System.Int32 item = oldTypeIndexToNewTypeIndex.Item

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex(item) //(Int32 typeIndex)

		    .Add()
		endif
        
		local6 += 1
		ulong local18 = 0

		.Dispose()

		if (constant34 != 0)
            goto INSN_1849ED865
        endif

		if (local6 == 0)
            goto INSN_1849ED6A4
        endif
		System.Int32 -1 = 4294967295

		INSN_1849ED6A4:
		ulong local20 = 0
		System.Int32 100 = 100
		System.Int32 3 = 3

		..ctor(100, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.World world = .World

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		System.UInt32 globalSystemVersion = .GlobalSystemVersion

		ProjectM.SLSEntityRemapping.RemapEntities()

		.PrintRemappingFailures()
		local19 += 1

		.Dispose()

		if (constant57 != 0)
            goto INSN_1849ED86F
        endif

		if (local19 == 0)
            goto INSN_1849ED81C
        endif
		System.Int32 local29 = local19 - 1

		if ( != 178)
            goto INSN_1849ED81C
        endif

		INSN_1849ED81C:

		.Dispose()

		if (constant63 != 0)
            goto INSN_1849ED889
        endif
		return
		throw new System.NullReferenceException()

		INSN_1849ED865:

		INSN_1849ED86F:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849ED889:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void PrintRemappingFailures(Unity.Collections.NativeList`1<ProjectM.SLSEntityRemapping/FailedRemapping> failedEntityRemappings, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> fromNewToOld, Unity.Collections.NativeArray`1<System.Int32> oldExistingVersionsByEntityIndex)
		ulong local4 = 0
		System.Collections.Generic.List`1<System.Reflection.FieldInfo> list = new System.Collections.Generic.List`1<System.Reflection.FieldInfo>()

		list..ctor()
		ulong local6 = 0

		System.Int32 length = failedEntityRemappings.Length

		if (length > 0)

		    ProjectM.SLSEntityRemapping/FailedRemapping item = failedEntityRemappings.Item
		    System.Int32 fieldOffset = item.FieldOffset
		    System.Int32 m_Length = oldExistingVersionsByEntityIndex.m_Length
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (local6 != -1)

		        list.Clear()

		        System.Type managedType = .GetManagedType()

		        System.Boolean boolean = ProjectM.SLSEntityRemapping.TryFindEntityOrBlobField(managedType, fieldOffset, list, local4) //(Type type, Int32 fieldOffset, List`1 fieldStack, Type& fieldType)

		        if (boolean != False)
		            ulong local16 = 0

		            while (local16 < )

		                ProjectM.PersistenceV2/IgnoreRemappingErrorAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.PersistenceV2/IgnoreRemappingErrorAttribute>()

		                if (customAttribute != 0)
                            goto INSN_1849EC84B
                        endif

		                [instruction error - managed method being called is null]

		                if (customAttribute == 0)

		                    System.String string = System.String.Concat("", ".") //(String str0, String str1)
		                endif
                        

		                System.SByte sByte = boolean.System.IConvertible.ToSByte()

		                System.String string2 = System.String.Concat()
		                local16 += 1
		            endwhile
                    

		            System.Boolean boolean2 = .TryGetValue()

		            if (boolean2 != False)
                        goto INSN_1849EC4ED
                    endif
		            ulong local25 = 0

		            [instruction error - managed method being called is null]

		            INSN_1849EC4ED:

		            Unity.Entities.EntityManager entityManager = boolean.EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>()

		            if (boolean3 == False)
                        goto INSN_1849EC573
                    endif

		            Unity.Entities.EntityManager entityManager2 = boolean.EntityManager

		            ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()

		            System.String string3 = System.String.Format(", PrefabGUID: '{0}", componentData) //(String format, Object arg0)

		            INSN_1849EC573:
		            System.Object[] local34 = new System.Object[8]

		            System.Char char = local4.System.IConvertible.ToChar()
		            local34[0] = char

		            System.String fullName = managedType.FullName
		            local34[1] = fullName
		            local34[2] = string2
		            local34[3] = local9
		            local34[4] = boolean2
		            local34[5] = string3
		            local34[6] = local4
		            local34[7] = fieldOffset

		            System.String string4 = System.String.Format("PersistenceV2 Warning - Failed to remap {0}-field in component '{1}' at field path '{2}' inside loaded entity '{3}' (old id '{4}'){5}. The field was targeting '{6}' which was not pointing at any entity we can remap during persistence (it is most likely excluded). If this isn't an error, fields can be tagged with [PersistenceV2.IgnoreRemappingError]. Failed field offset: '{7}'.", local34) //(String format, Object[] args)

		            UnityEngine.Debug.LogWarning(string4) //(Object message)
		        else

		            System.String fullName2 = managedType.FullName

		            System.String string5 = System.String.Format("PersistenceV2 - Shouldn't happen. Failed to remap entity/blob-reference field in component '{0}', but then also failed to actually find that field inside the actual component type. The FieldOffset was {1}. Entity containing component: '{2}'", fullName2, fullName2, fullName2) //(String format, Object arg0, Object arg1, Object arg2)

		            UnityEngine.Debug.LogError(string5) //(Object message)
		        endif
                
		    endif
            
		    local6 += 1

		    System.Int32 length2 = failedEntityRemappings.Length
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void SetupOldToNewEntityRemappingHashMap(ProjectM.DeserializationJobData deserializationJobData, Unity.Collections.Allocator allocator, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>& fromOldToNew, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>& fromNewToOld)
		. = 18446744073709551614
		System.Int32 local5 = allocator.value__
		ulong local6 = 0
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype> archetypes = deserializationJobData.Archetypes
		System.Func`2<ProjectM.DeserializationJobData/DeserializedArchetype,System.Int32> <>9__16_0 = ProjectM.LoadPersistenceSystemV2/<>c.<>9__16_0

		if (<>9__16_0 == 0)
		    ProjectM.LoadPersistenceSystemV2/<>c <>c = ProjectM.LoadPersistenceSystemV2/<>c.<>9
		    System.Func`2<ProjectM.DeserializationJobData/DeserializedArchetype,System.Int32> func = new System.Func`2<ProjectM.DeserializationJobData/DeserializedArchetype,System.Int32>()

		    func..ctor(<>c, {'<SetupOldToNewEntityRemappingHashMap>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.LoadPersistenceSystemV2/<>c.<>9 = func
		endif
        

		System.Int32 int32 = System.Linq.Enumerable.Sum<ProjectM.DeserializationJobData/DeserializedArchetype>(archetypes, <>9__16_0) //(IEnumerable`1 source, Func`2 selector)
		ProjectM.DeserializationJobData/HeaderData header = deserializationJobData.Header
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData> oldPrefabEntities = header.OldPrefabEntities
		System.Func`2<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData>,System.Int32> <>9__16_1 = ProjectM.LoadPersistenceSystemV2/<>c.<>9__16_1

		if (<>9__16_1 != 0)
            goto INSN_1849EE04E
        endif
		ProjectM.LoadPersistenceSystemV2/<>c <>c2 = ProjectM.LoadPersistenceSystemV2/<>c.<>9
		System.Func`2<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData>,System.Int32> func2 = new System.Func`2<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData>,System.Int32>()

		func2..ctor(<>c2, {'<SetupOldToNewEntityRemappingHashMap>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.LoadPersistenceSystemV2/<>c.<>9 = func2

		INSN_1849EE04E:

		System.Int32 int322 = System.Linq.Enumerable.Sum<System.Collections.Generic.KeyValuePair`2<ProjectM.PrefabGUID,ProjectM.DeserializationJobData/OldPrefabData>>(oldPrefabEntities, func2) //(IEnumerable`1 source, Func`2 selector)
		ulong local19 = 0

		..ctor()
		fromOldToNew.m_HashMapData = local19
		ulong local20 = 0

		..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()
		ulong local24 = 0

		if (boolean == False)
            goto INSN_1849EE1E6
        endif

		System.Int32 entityCount = local6.EntityCount

		if (local24 < entityCount)
		    System.Int32 16 = 16

		    Unity.Entities.Entity item = .Item
		    System.Int32 32 = 32

		    Unity.Entities.Entity item2 = .Item

		    fromOldToNew.set_Item(item, item2) //(TKey key, TValue value)
		    System.Int32 32 = 32

		    Unity.Entities.Entity item3 = .Item
		    System.Int32 16 = 16

		    Unity.Entities.Entity item4 = .Item

		    .set_Item(item3, item4) //(TKey key, TValue value)
		    local24 += 1
		endwhile
        
		goto INSN_1849EE9A8
        
		local6 += 1

		.Dispose()

		if (constant109 != 0)
            goto INSN_1849EE9AE
        endif

		if (local6 == 0)
            goto INSN_1849EE25F
        endif
		System.Int32 -1 = 4294967295

		INSN_1849EE25F:

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator2.current
		System.Int32 getEnumeratorRetType = enumerator2.getEnumeratorRetType

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1849EE8FD
        endif

		System.Boolean boolean3 = .TryGetValue()

		if (boolean3 == False)
            goto INSN_1849EE899
        endif

		System.Boolean boolean4 = .TryAdd()

		if (boolean4 != False)
            goto INSN_1849EE43F
        endif

		Unity.Entities.Entity item5 = .Item

		[instruction error - managed method being called is null]

		if (item5 == 0)
            goto INSN_1849EE43F
        endif

		Unity.Entities.Entity item6 = .Item

		System.String string = System.String.Format("Registering multiple different prefabs in fromOldToNew! {0} and {1} as the same prefab!", item6, item6) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1849EE43F:

		System.Boolean boolean5 = .TryAdd()

		if (boolean5 != False)
            goto INSN_1849EE517
        endif

		Unity.Entities.Entity item7 = .Item

		[instruction error - managed method being called is null]

		if (item7 == 0)
            goto INSN_1849EE517
        endif

		Unity.Entities.Entity item8 = .Item

		System.String string2 = System.String.Format("Registering multiple different prefabs in fromNewToOld! {0} and {1} as the same prefab!", item8, item8) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_1849EE517:

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean6 = .HasComponent<Unity.Entities.LinkedEntityGroup>(local6) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1849EE827
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		System.Int32 length = .Length
		System.Int64 local65 = 1

		System.Int32 length2 = .Length

		if (local65 >= length2)
            goto INSN_1849EE2F0
        endif

		Unity.Entities.LinkedEntityGroup item9 = .Item

		System.Boolean boolean7 = .TryAdd(item9, item9) //(TKey key, TValue item)

		if (boolean7 != False)
            goto INSN_1849EE6CB
        endif

		Unity.Entities.Entity item10 = .Item

		[instruction error - managed method being called is null]

		if (item10 == 0)
            goto INSN_1849EE6CB
        endif

		Unity.Entities.Entity item11 = .Item

		System.String string3 = System.String.Format("Registering multiple different prefabs in fromOldToNew! {0} and linked {1} as the same prefab!", item11, item11) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_1849EE6CB:

		System.Boolean boolean8 = .TryAdd(item9, item9) //(TKey key, TValue item)

		if (boolean8 != False)
            goto INSN_1849EE797
        endif

		Unity.Entities.Entity item12 = .Item

		[instruction error - managed method being called is null]

		if (item12 == 0)
            goto INSN_1849EE797
        endif

		Unity.Entities.Entity item13 = .Item

		System.String string4 = System.String.Format("Registering multiple different prefabs in fromNewToOld! {0} and linked {1} as the same prefab!", item13, item13) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string4) //(Object message)

		INSN_1849EE797:
		local65 += 1

		System.Int32 length3 = .Length

		System.String string5 = System.String.Format("PersistenceV2 - PrefabGUID '{0}' used to have {1} LinkedEntities but now has {2}. Incompatible header data.", current, current, length3) //(String format, Object arg0, Object arg1, Object arg2)

		INSN_1849EE827:

		System.String string6 = System.String.Format("PersistenceV2 - PrefabGUID '{0}' used to have {1} LinkedEntities but no loner has them. Incompatible header data.", current, current) //(String format, Object arg0, Object arg1)

		INSN_1849EE899:

		System.String string7 = System.String.Format("PersistenceV2 - PrefabGUID '{0}' used to exist in deserialized save file, but doesn't exist any longer. If there were any serialized links to it, they'll trigger errors.", current) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string7) //(Object message)

		INSN_1849EE8FD:

		.Dispose()

		if (local86 != 0)
            goto INSN_1849EE9C4
        endif
		ulong local93 = 0

		[instruction error - managed method being called is null]
		ulong local94 = 0

		[instruction error - managed method being called is null]

		.set_Item(local34, local34) //(TKey key, TValue value)
		ulong local95 = 0

		[instruction error - managed method being called is null]
		ulong local96 = 0

		[instruction error - managed method being called is null]

		.set_Item(local34, local34) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()

		INSN_1849EE9A8:
		throw new System.NullReferenceException()

		INSN_1849EE9AE:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849EE9C4:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void CopyDataFromPrefabs(ProjectM.DeserializationJobData jobData)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex<ProjectM.PrefabGUID>()

		Unity.Collections.NativeArray`1<TValue> valueArray = .GetValueArray()
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(local4, 3) //(Int32 capacity, Allocator allocator)

		Unity.Collections.HashSetExtensions.UnionWith<Unity.Entities.Entity>()
		System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype> archetypes = jobData.Archetypes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Int32 48 = 48

		    System.Int32 length = .Length

		    if (local3 < length)
		        System.Int32 48 = 48

		        Unity.Entities.ComponentType item = .Item

		        if (item == typeIndex)
                    goto INSN_1849E7199
                endif
		        local3 += 1
		    endwhile
            
		    goto INSN_1849E7D5D
            

		    ..ctor()
		    System.Int32 32 = 32

		    System.Int32 length2 = .Length

		    if (local3 >= length2)
                goto INSN_1849E79A7
            endif
		    System.Int32 32 = 32

		    Unity.Entities.Entity item2 = .Item

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Transforms.Parent>(item2) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_1849E79A0
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(item2) //(Entity entity)
		    System.Int32 local29 = componentData.GuidHash
		    System.Int32 local30 = componentData.GuidHash

		    System.Boolean boolean3 = .TryGetValue(local30, local3) //(TKey key, TValue& item)

		    if (boolean3 == False)
                goto INSN_1849E7C05
            endif

		    .Clear()

		    .Add(local3, item2) //(TKey key, TValue item)

		    System.Boolean boolean4 = .HasComponent<Unity.Entities.LinkedEntityGroup>(local3) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_1849E7443
            endif

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Boolean boolean5 = .HasComponent<Unity.Entities.LinkedEntityGroup>(item2) //(Entity entity)

		    if (boolean5 != False)
                goto INSN_1849E7367
            endif

		    System.Int32 length3 = .Length

		    if (local3 >= length3)
                goto INSN_1849E743C
            endif

		    Unity.Entities.LinkedEntityGroup item3 = .Item
		    ulong local38 = 0

		    [instruction error - managed method being called is null]

		    .set_Item(item3, item3) //(TKey key, TValue value)
		    local3 += 1

		    INSN_1849E7367:

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length4 = .Length

		    if (local3 >= length4)
                goto INSN_1849E743C
            endif

		    System.Int32 length5 = .Length

		    Unity.Entities.LinkedEntityGroup item4 = .Item
		    ulong local44 = 0

		    [instruction error - managed method being called is null]

		    .set_Item(item4, item4) //(TKey key, TValue value)
		    local3 += 1

		    T item5 = .Item

		    Unity.Entities.LinkedEntityGroup item6 = .Item

		    .set_Item(item5, item6) //(TKey key, TValue value)
		    local3 += 1

		    INSN_1849E743C:

		    INSN_1849E7443:

		    System.Boolean boolean6 = .Remove(item2) //(T item)

		    ProjectM.LoadPersistenceSystemV2.CopyDataFromPrefabEntityToEntity()

		    System.Boolean boolean7 = .HasComponent<Unity.Entities.LinkedEntityGroup>(local3) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_1849E7998
            endif

		    System.Boolean boolean8 = .HasComponent<Unity.Entities.LinkedEntityGroup>(item2) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_1849E7902
            endif

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer3 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer4 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length6 = .Length

		    System.Int32 length7 = .Length

		    System.Int32 length8 = .Length

		    while (1 < length8)

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer5 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer6 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		        Unity.Entities.LinkedEntityGroup item7 = .Item

		        Unity.Entities.LinkedEntityGroup item8 = .Item

		        System.Boolean boolean9 = .Exists()

		        if (boolean9 != False)
		            System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.DeserializationJobData/DeserializedArchetype> entityToArchetype = jobData.EntityToArchetype

		            System.Boolean boolean10 = entityToArchetype.TryGetValue()

		            if (boolean10 == False)
                        goto INSN_1849E76BC
                    endif

		            System.Boolean boolean11 = .Remove(item7) //(T item)

		            ProjectM.LoadPersistenceSystemV2.CopyDataFromPrefabEntityToEntity()
		        endif
                
		         += 1
		    endwhile
            
		    goto INSN_1849E7986
            

		    System.String string = System.String.Format("LinkedEntity {0}:{1} with PrefabGUID {2} could not be found after loading despite existing. This is probably a bug.", boolean9, boolean9, boolean9) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    System.Object[] local76 = new System.Object[4]
		    local76[0] = local76
		    local76[1] = local76

		    System.Int32 length9 = .Length
		    local76[2] = length9

		    System.Int32 length10 = .Length
		    length9 = length10
		    local76[3] = length9
		    length10 = length9

		    System.String string2 = System.String.Format("PersistenceV2 - Deserialized Entity {0} with PrefabGUID {1} that had less linked entities than it's prefab. LinkedGroupLength in Entity: {2}, Prefab: {3}", local76) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    local3 += 1

		    INSN_1849E7902:

		    System.String string3 = System.String.Format("PersistenceV2 - Deserialized Entity {0} with PrefabGUID {1} that didn't have a LinkedEntityGroup, but the prefab had one.", string2, string2) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    local3 += 1

		    INSN_1849E7986:

		    INSN_1849E7998:

		    INSN_1849E79A0:
		    item2 += 1

		    INSN_1849E79A7:

		    .Dispose()
		endif
        
		local3 += 1

		.Dispose()

		if (constant233 != 0)
            goto INSN_1849E7D63
        endif

		if (local3 == 0)
            goto INSN_1849E7A2A
        endif
		System.Int32 -1 = 4294967295

		INSN_1849E7A2A:

		.Debug_ValidateAllEntityDataCopied()

		Unity.Entities.World world2 = .World
		System.String Name = world2.<Name>k__BackingField

		System.Boolean boolean12 = System.String.op_Inequality(Name, "PersistenceTest") //(String a, String b)

		if (boolean12 == False)
            goto INSN_1849E7B24
        endif

		System.Int32 count = Name.Count

		System.String string4 = System.String.Format("PersistenceV2 - Finished Loading {0} Entities spread over {1} Archetypes.", count, count) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string4) //(Object message)

		INSN_1849E7B24:
		local88 += 1

		.Dispose()

		if (count != 0)
            goto INSN_1849E7D87
        endif

		if (local88 == 0)
            goto INSN_1849E7B7A
        endif
		System.Int32 local101 = local88 - 1

		if ( != 0x452)
            goto INSN_1849E7B7A
        endif

		INSN_1849E7B7A:
		throw new System.MissingMethodException()

		if (count != 0)
            goto INSN_1849E7D92
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849E7C05:

		System.Int32 int32 = .Count()

		System.String string5 = System.String.Format()

		UnityEngine.Debug.LogError(string5) //(Object message)

		System.String string6 = System.String.Format()
		System.Exception exception = new System.Exception()

		exception..ctor(string6) //(String message)
		throw new System.NullReferenceException()

		INSN_1849E7D5D:
		throw new System.NullReferenceException()

		INSN_1849E7D63:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849E7D87:

		INSN_1849E7D92:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void Debug_ValidateAllEntityDataCopied(ProjectM.DeserializationJobData jobData, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> nonRemappedEntitiesHashSet)
		System.Int32 80 = 80
		System.Int32 80 = 80
		System.Int32 80 = 80
		ulong local7 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		if (local7 < )
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.DeserializationJobData/DeserializedArchetype> entityToArchetype = jobData.EntityToArchetype

		    ProjectM.DeserializationJobData/DeserializedArchetype item = entityToArchetype.Item

		    System.Int32 length = .Length

		    if (local7 >= length)
                goto INSN_1849E80C3
            endif

		    Unity.Entities.ComponentType item2 = .Item
		    System.Int32 local16 = item2.TypeIndex

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local16) //(Int32 typeIndex)
		    System.Int32 bufferCapacity = typeInfo.BufferCapacity
		    System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		    System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		    System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		    System.Boolean isZeroSized = .IsZeroSized

		    if (isZeroSized != False)

		        if (bufferCapacity != 2)
                    goto INSN_1849E80BC
                endif
		    endif
            
		     += 48
		    System.Int32 local26 = item2.TypeIndex

		    [instruction error - managed method being called is null]

		    if (isZeroSized == False)
                goto INSN_1849E80BC
            endif

		    [instruction error - managed method being called is null]

		    if (isZeroSized != False)
                goto INSN_1849E8084
            endif

		    System.Type type = .Type

		    if (type == 0)
                goto INSN_1849E8061
            endif

		    System.String fullName = type.FullName

		    INSN_1849E8061:

		    System.String string = System.String.Concat("", ", ", local7) //(String str0, String str1, String str2)
		    local7 += 1
		endwhile
        
		goto INSN_1849E849C
        

		System.Type type2 = .Type

		if (type2 == 0)
            goto INSN_1849E80A3
        endif

		System.String fullName2 = type2.FullName

		INSN_1849E80A3:

		System.String string2 = System.String.Concat(string, local7) //(String str0, String str1)

		INSN_1849E80BC:
		local7 += 1

		INSN_1849E80C3:

		System.Int32 length2 = .Length

		if (local7 >= length2)
            goto INSN_1849E8208
        endif

		Unity.Entities.ComponentType item3 = .Item
		System.Int32 local40 = item3.TypeIndex

		Unity.Entities.TypeManager/TypeInfo typeInfo2 = Unity.Entities.TypeManager.GetTypeInfo(local40) //(Int32 typeIndex)
		System.Int32 bufferCapacity2 = typeInfo2.BufferCapacity
		System.UInt64 stableTypeHash2 = typeInfo2.StableTypeHash
		System.Int32 _HasBlobAssetRefs2 = typeInfo2._HasBlobAssetRefs
		System.Int32 writeGroupStartIndex2 = typeInfo2.WriteGroupStartIndex

		if (typeInfo2 == 0)
            goto INSN_1849E8201
        endif

		[instruction error - managed method being called is null]

		if (typeInfo2 != 0)
            goto INSN_1849E81CE
        endif

		System.Type type3 = .Type

		if (type3 == 0)
            goto INSN_1849E81B0
        endif

		System.String fullName3 = type3.FullName

		INSN_1849E81B0:

		System.String string3 = System.String.Concat("", ", ", local7) //(String str0, String str1, String str2)
		local7 += 1

		INSN_1849E81CE:

		System.Type type4 = .Type

		if (type4 == 0)
            goto INSN_1849E81ED
        endif

		System.String fullName4 = type4.FullName

		INSN_1849E81ED:

		System.String string4 = System.String.Concat(string3, local7) //(String str0, String str1)

		INSN_1849E8201:
		local7 += 1

		INSN_1849E8208:

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string2) //(String value)
		System.Boolean local60 = isNullOrEmpty == False

		System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(string4) //(String value)
		System.Boolean local63 = isNullOrEmpty2 == False

		if (isNullOrEmpty2 == False)
            goto INSN_1849E8439
        endif

		System.Int32 length3 = .Length

		if (local7 >= length3)
            goto INSN_1849E8373
        endif

		Unity.Entities.ComponentType item4 = .Item
		System.Int32 local67 = item4.TypeIndex

		Unity.Entities.TypeManager/TypeInfo typeInfo3 = Unity.Entities.TypeManager.GetTypeInfo(local67) //(Int32 typeIndex)
		System.Int32 bufferCapacity3 = typeInfo3.BufferCapacity
		System.UInt64 stableTypeHash3 = typeInfo3.StableTypeHash
		System.Int32 _HasBlobAssetRefs3 = typeInfo3._HasBlobAssetRefs
		System.Int32 writeGroupStartIndex3 = typeInfo3.WriteGroupStartIndex

		[instruction error - managed method being called is null]

		if (typeInfo3 != 0)
            goto INSN_1849E8339
        endif

		System.Type type5 = .Type

		if (type5 == 0)
            goto INSN_1849E831B
        endif

		System.String fullName5 = type5.FullName

		INSN_1849E831B:

		System.String string5 = System.String.Concat("", ", ", local7) //(String str0, String str1, String str2)
		local7 += 1

		INSN_1849E8339:

		System.Type type6 = .Type

		if (type6 == 0)
            goto INSN_1849E8358
        endif

		System.String fullName6 = type6.FullName

		INSN_1849E8358:

		System.String string6 = System.String.Concat(string5, local7) //(String str0, String str1)
		local7 += 1

		INSN_1849E8373:

		if ( == 0)
            goto INSN_1849E83D7
        endif

		System.String string7 = System.String.Format("PersistenceV2 - Entity '{0}' had components that were excluded from serialization that we could not load any data to (the entity was not a remappable prefab).
        The failing components: '{1}'
        The full entity archetype: {2}'", string6, string2, string6) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string7) //(Object message)

		INSN_1849E83D7:

		if ( == 0)
            goto INSN_1849E8439
        endif

		System.String string8 = System.String.Format("PersistenceV2 - Entity '{0}' had components with blob-assets that we could not remap BlobAssetReferences for (the entity was not a remappable prefab).
        The failing components: '{1}'
        The full entity archetype: {2}'", string7, string4, string6) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string8) //(Object message)

		INSN_1849E8439:
		local7 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local88 != 0)
        goto INSN_1849E84AC
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849E849C:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849E84AC:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	static System.Void CopyDataFromPrefabEntityToEntity(Unity.Entities.EntityManager entityManager, ProjectM.DeserializationJobData/HeaderData headerData, ProjectM.DeserializationJobData/DeserializedArchetype deserializedArchetype, Unity.Entities.Entity srcEntity, Unity.Entities.Entity dstEntity, ProjectM.PrefabGUID prefabGUID, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> prefabRemapping)
		. = 18446744073709551614
		ulong local7 = 0
		System.Int32 80 = 80

		System.Int32 length = .Length

		if (local7 >= length)
            goto INSN_1849E6B29
        endif

		Unity.Entities.ComponentType item = .Item
		System.Int32 local12 = item.TypeIndex

		[instruction error - managed method being called is null]

		if (item != 0)

		    [instruction error - managed method being called is null]

		    if (item != 0)

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1849E68A3
                endif
		    endif
            

		    System.Boolean boolean = ProjectM.SLSEntityRemapping.RemapEntityComponent()
		    System.Int32 local19 = item.TypeIndex

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local19) //(Int32 typeIndex)
		    System.Int32 bufferCapacity = typeInfo.BufferCapacity
		    System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		    System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		    System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		    System.Boolean boolean2 = UnsafeEntityManagerUtility.HasComponent()

		    if (boolean2 != False)
                goto INSN_1849E67E1
            endif

		    System.Type type = .Type

		    System.String fullName = type.FullName

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, srcEntity) //(EntityManager entityManager, Entity entity)

		    System.String string = System.String.Format("PersistenceV2 - Component '{0}' is not found on the prefab entity {1} prefabGUID: {2}.", fullName, debugName, debugName) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_1849E67E1:

		    System.Boolean boolean3 = UnsafeEntityManagerUtility.HasComponent()

		    if (boolean3 != False)
                goto INSN_1849E68B3
            endif

		    System.Type type2 = .Type

		    System.String fullName2 = type2.FullName

		    System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		    System.String string2 = System.String.Format("PersistenceV2 - Component '{0}' is not found on the loaded entity {1} prefabGUID: {2}.", fullName2, debugName2, debugName2) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		local7 += 1
		endwhile
    
		goto INSN_1849E6CD4
    

		if (constant60 == 0)
        goto INSN_1849E689B
    endif

		[instruction error - managed method being called is null]

		if (item != 0)
        goto INSN_1849E69C7
    endif
		System.Int32 local51 = item.TypeIndex

		System.Boolean isBuffer = Unity.Entities.TypeManager.IsBuffer(local51) //(Int32 typeIndex)

		if (isBuffer != False)
        goto INSN_1849E6968
    endif

		System.Void* componentDataRawRO = UnsafeEntityManagerUtility.GetComponentDataRawRO()

		UnsafeEntityManagerUtility.SetComponentDataRaw()

		System.Type type3 = .Type

		INSN_1849E6968:
		ulong local59 = 0

		System.Byte* bufferDataRaw = UnsafeEntityManagerUtility.GetBufferDataRaw()

		UnsafeEntityManagerUtility.SetBufferDataRaw()
		local7 += 1

		INSN_1849E69C7:

		UnsafeEntityManagerUtility.CopySharedComponentData()
		System.Int64 local63 = 4
		System.Object[] local64 = new System.Object[4]
		local64[0] = Entity
		local64[1] = Entity
		local64[2] = Int32

		if (local64.Length > 3)
        goto INSN_1849E6C2F
    endif

		INSN_1849E6B29:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void DeserializeWorldData(System.String loadPathDirectory, Unity.Collections.NativeArray`1<System.Int32>& existingVersionsByEntityIndex)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.String string = System.IO.Path.Combine(loadPathDirectory, "WorldData.save") //(String path1, String path2)

		System.Byte[] byteArray = System.IO.File.ReadAllBytes(string) //(String path)

		..ctor()
		System.Int32 length = byteArray.Length
		ulong local10 = 0
		ulong local11 = 0

		..ctor(local3, length, local11) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		[instruction error - managed method being called is null]
		ulong local13 = 0

		..ctor()
		existingVersionsByEntityIndex.m_Buffer = local13

		.ReadArray<System.Int32>(local13, local10) //(NativeArray`1 elements, Int32 count)
		throw new System.MissingMethodException()

		if (constant27 == 0)
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("PersistenceV2 - Failed to load WorldData.save properly") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void DeserializeSystemData(System.String loadPathDirectory)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.String string = System.IO.Path.Combine(loadPathDirectory, "Systems.save") //(String path1, String path2)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.IPersistentSystemSerializer> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.IPersistentSystemSerializer>()

		dictionary..ctor()

		Unity.Entities.World world = base.World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (boolean != False)
		        throw new System.NullReferenceException()

		        if (local16 != 0)
                    goto INSN_1849EAB0F
                endif
		        throw new System.NullReferenceException()
		    endif
            
		    local3 += 1
		    ulong local20 = 0

		    .Dispose()

		    if (local3 != 0)
                goto INSN_1849EAB92
            endif

		    if (local3 == 0)
                goto INSN_1849EA6AB
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1849EA6AB:

		    System.Byte[] byteArray = System.IO.File.ReadAllBytes(string) //(String path)

		    ..ctor()
		    System.Int32 length = byteArray.Length
		    ulong local26 = 0
		    ulong local27 = 0

		    ..ctor(local2, length, local27) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		    System.Double double = .ReadDouble()
		    ulong local30 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime

		    Unity.Entities.World world2 = .World

		    System.Single maximumDeltaTime = world2.MaximumDeltaTime

		    [instruction error - managed method being called is null]

		    if (world2 != 0)
                goto INSN_1849EA795
            endif

		    if (maximumDeltaTime <= deltaTime)
                goto INSN_1849EA798
            endif

		    INSN_1849EA795:
		    maximumDeltaTime = deltaTime

		    INSN_1849EA798:

		    Unity.Entities.World world3 = .World

		    Unity.Entities.World world4 = .World

		    Unity.Core.TimeData time = world4.Time
		    System.Int32 frameCount = time.FrameCount
		    ulong local44 = 0

		    ..ctor(double, maximumDeltaTime, frameCount) //(Double elapsedTime, Single deltaTime, Int32 frameCount)

		    world3.SetTime(local44) //(TimeData newTimeData)

		    [instruction error - managed method being called is null]

		    if (local20 >= local44)
                goto INSN_1849EAABA
            endif

		    System.Boolean boolean2 = .ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1849EA965
            endif

		    Unity.Collections.FixedString128 fixedString128 = .ReadFixedString128()
		      = fixedString128.
		    System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		    System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		    System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		    System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		    System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		    System.String string2 = .ToString()

		    .ReadPadBits()

		    [instruction error - managed method being called is null]

		    System.Boolean boolean3 = dictionary.TryGetValue(string2, local3) //(TKey key, TValue& value)

		    if (boolean3 == False)
                goto INSN_1849EAA6A
            endif

		    .ReadPadBits()

		    INSN_1849EA965:
		    local20 += 1

		    if (local20 == 0)
                goto INSN_1849EA9D4
            endif

		    System.String string3 = local20.ToString()
		    ulong local66 = 0

		    INSN_1849EA9D4:

		    System.String string4 = System.String.Concat("PersistenceV2 - Failed to load systemdata for system ", string2, ". Exception: ", local66) //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		    local20 += 1

		    INSN_1849EAA6A:

		    System.String string5 = System.String.Concat("PersistenceV2 - Could not find matching persistent system with identifier '", "PersistenceV2 - Failed to load systemdata for system ", "' when deserializing system data.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string5) //(Object message)
		    local20 += 1

		    INSN_1849EAABA:
		    throw new System.MissingMethodException()

		    if (local3 != 0)
                goto INSN_1849EABBD
            endif
		    return

		    INSN_1849EAB0F:
		    throw new System.NullReferenceException()

		    System.String string6 = System.String.Concat()
		    System.Exception exception = new System.Exception()

		    exception..ctor(string6) //(String message)
		    throw new System.NullReferenceException()

		    INSN_1849EAB92:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1849EABBD:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void DebugAndValidateData(ProjectM.DeserializationJobData deserializationJobData)



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void RemapAIBlackboards(Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> fromOldToNewEntity, Unity.Collections.NativeArray`1<System.Int32> oldExistingVersionsByEntityIndex)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local6 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local7 = new Unity.Entities.EntityQueryDesc[0]
		System.Int32 3 = 3
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local8[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.BlackboardElement>()
		local8[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeBinding>()
		local8[2] = componentType3
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local8) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1849ED3A1
            endif
		endif
        
		local7[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._LoadedBehaviourTreesQuery = constant55
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (local4 >= )
            goto INSN_1849ED328
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Behaviours.BehaviourTreeBinding componentData = .GetComponentData<ProjectM.Behaviours.BehaviourTreeBinding>()
		ProjectM.PrefabGUID local23 = componentData.PrefabGUID

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer = .GetBuffer<Stunlock.Sequencer.BlackboardElement>()

		..ctor()
		System.Int32 local29 = local23.GuidHash

		System.Boolean boolean = .TryGetValue(local29, local4) //(TKey key, TValue& item)

		if (boolean == False)
            goto INSN_1849ED2EF
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Behaviours.BehaviourTreeBlackboardEntityFieldElement>(local4) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1849ED295
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeBlackboardEntityFieldElement> buffer2 = .GetBuffer<ProjectM.Behaviours.BehaviourTreeBlackboardEntityFieldElement>()

		System.Int32 length = .Length

		if (local4 >= length)
            goto INSN_1849ED31B
        endif

		ProjectM.Behaviours.BehaviourTreeBlackboardEntityFieldElement item = .Item
		System.Int32 local40 = item.BlackboardIndex

		Unity.Entities.Entity entity = local4.ReadRegister<Unity.Entities.Entity>(local40) //(Int32 registerIndex)
		ulong local42 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (entity == 0)
            goto INSN_1849ED28D
        endif

		System.Boolean boolean3 = .TryGetValue(entity, local4) //(TKey key, TValue& item)

		if (boolean3 != False)
            goto INSN_1849ED260
        endif

		System.String string = .ToString()

		System.String string2 = System.String.Concat("{Field Name: <Unavailable>, Index: ", string, "}") //(String str0, String str1, String str2)

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.Behaviours.BehaviourTreeBlackboardDebugElement>(local4) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1849ED1AD
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeBlackboardDebugElement> buffer3 = .GetBuffer<ProjectM.Behaviours.BehaviourTreeBlackboardDebugElement>()

		System.Int32 length2 = .Length

		if (local4 >= length2)
            goto INSN_1849ED1A2
        endif

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if ( != item)
            goto INSN_1849ED19A
        endif
		System.String[] local62 = new System.String[7]
		local62[0] = "{Field Name: "

		System.String string3 = .ToString()
		local62[1] = string3
		local62[2] = ", GUID: "

		System.String string4 = .ToString()
		local62[3] = string4
		local62[4] = ", Index: "

		System.String string5 = .ToString()
		local62[5] = string5
		local62[6] = "}"

		System.String string6 = System.String.Concat(local62) //(String[] values)

		INSN_1849ED19A:
		local4 += 1

		INSN_1849ED1A2:
		ulong local73 = 0

		INSN_1849ED1AD:
		ulong local74 = 0
		System.Int32 local75 = entity.Index

		if (local4 == -1)
            goto INSN_1849ED252
        endif

		if (local4 != entity)
            goto INSN_1849ED252
        endif

		if (local74 == 0)
            goto INSN_1849ED252
        endif

		System.String string7 = System.String.Format("PersistenceV2 - Missing Entity Remapping in Blackboard on loaded AI with BehaviourTree of PrefabGUID {0}. BehaviourTree Field {1}. Entity field wasn't a loaded entity. Did we point at something static, or a prefab? This needs to be looked at. Broken pointer! Loaded value was: {2}", string6, string6, string6) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string7) //(Object message)

		INSN_1849ED252:
		ulong local78 = 0

		[instruction error - managed method being called is null]

		INSN_1849ED260:

		local4.WriteRegister<Unity.Entities.Entity>()

		INSN_1849ED28D:
		local4 += 1

		INSN_1849ED295:

		System.String string8 = System.String.Format("PersistenceV2 - Loaded AI had BehaviourTreeInstance binding {0} which didn't have BehaviourTreeBlackboardEntityFieldElement", string7) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string8) //(Object message)
		string6 += 1

		INSN_1849ED2EF:

		System.String string9 = System.String.Format("PersistenceV2 - Loaded AI didn't have a valid BehaviourTreeInstance binding. Pointed at PrefabGUID {0} which didn't exist in PrefabLookupMap.", string8) //(String format, Object arg0)

		INSN_1849ED31B:
		local4 += 1

		INSN_1849ED328:
		throw new System.MissingMethodException()

		if (local85 != 0)
            goto INSN_1849ED431
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_1849ED3A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void .ctor()
		this._WaitSomeFramesBeforeInitOnStartup = 5

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LoadPersistenceSystemV2
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_26 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerRuntimeSettings>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_27 = constant19
		return
		throw new System.NullReferenceException()


