Type: PersistenceCompatibilityData


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static System.Void SerializeHeader(ProjectM.Compatibility.PersistenceCompatibilityData compatibilityData, System.IO.BinaryWriter writer)
		System.Int32 headerVersion = compatibilityData.HeaderVersion

		writer.Write(headerVersion) //(Int32 value)

		writer.Write()

		ProjectM.Compatibility.PersistenceCompatibilityData.SerializeGameDataCollection()

		ProjectM.Compatibility.PersistenceCompatibilityData.SerializeWorldData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static System.Void SerializeGameDataCollection(ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection& gameData, System.IO.BinaryWriter writer)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Int32>()

		dictionary..ctor()

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,TValue> keys = .Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    throw new System.NullReferenceException()
		    local4 += 1
		endif
        
		local4 += 1

		.Dispose()

		if (constant57 != 0)
            goto INSN_184B71E2E
        endif

		if (local4 == 0)
            goto INSN_184B715A7
        endif
		System.Int32 -1 = 4294967295

		INSN_184B715A7:

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,TValue> keys2 = .Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_184B7162C
        endif
		throw new System.NullReferenceException()
		local4 += 1

		INSN_184B7162C:
		local13 += 1

		.Dispose()

		if (constant77 != 0)
            goto INSN_184B71E3F
        endif

		if (local13 == 0)
            goto INSN_184B71692
        endif
		System.Int32 local21 = local13 - 1

		INSN_184B71692:

		System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.Int32>> list = System.Linq.Enumerable.ToList<System.Collections.Generic.KeyValuePair`2<System.String,System.Int32>>(dictionary) //(IEnumerable`1 source)
		System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.Int32>> <>9__6_3 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9__6_3

		if (<>9__6_3 != 0)
            goto INSN_184B7175C
        endif
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c <>c = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9
		System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.Int32>> comparison = new System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.Int32>>()

		comparison..ctor(<>c, {'<SerializeGameDataCollection>b__6_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9 = comparison

		INSN_184B7175C:

		list.Sort(comparison) //(Comparison`1 comparison)

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		T current = enumerator3.current

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184B71814
        endif
		  = boolean3.
		  = boolean3.

		INSN_184B71814:
		ulong local32 = 0

		.Dispose()

		if (constant113 != 0)
            goto INSN_184B71E4A
        endif

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = .Values

		System.Collections.Generic.List`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> list2 = System.Linq.Enumerable.ToList<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>(values) //(IEnumerable`1 source)
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> <>9__6_0 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9__6_0

		if (<>9__6_0 != 0)
            goto INSN_184B7192B
        endif
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c <>c2 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> comparison2 = new System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		comparison2..ctor(<>c2, {'<SerializeGameDataCollection>b__6_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9 = comparison2

		INSN_184B7192B:

		list2.Sort(comparison2) //(Comparison`1 comparison)
		System.Int32 _size = list2._size

		if (local32 >= _size)
            goto INSN_184B71A17
        endif
		ulong local40 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list2._items
		T t = _items[local32]

		System.Int32 item = dictionary.Item

		..ctor()
		  = item.
		  = item.
		local32 += 1
		local32 += 24

		INSN_184B71A17:

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values2 = local32.Values

		System.Collections.Generic.List`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> list3 = System.Linq.Enumerable.ToList<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>(values2) //(IEnumerable`1 source)
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> <>9__6_1 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9__6_1

		if (<>9__6_1 != 0)
            goto INSN_184B71AEA
        endif
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c <>c3 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> comparison3 = new System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		comparison3..ctor(<>c3, {'<SerializeGameDataCollection>b__6_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9 = comparison3

		INSN_184B71AEA:

		list3.Sort(comparison3) //(Comparison`1 comparison)
		System.Int32 _size2 = list3._size

		if (local32 >= _size2)
            goto INSN_184B71BD7
        endif
		ulong local51 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list3._items
		T t2 = _items2[local32]

		System.Int32 item2 = dictionary.Item

		..ctor()
		  = item2.
		  = item2.
		local32 += 1
		local32 += 24

		INSN_184B71BD7:

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values3 = local32.Values

		System.Collections.Generic.List`1<ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> list4 = System.Linq.Enumerable.ToList<ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation>(values3) //(IEnumerable`1 source)
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> <>9__6_2 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9__6_2

		if (<>9__6_2 != 0)
            goto INSN_184B71CBA
        endif
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c <>c4 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> comparison4 = new System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation>()

		comparison4..ctor(<>c4, {'<SerializeGameDataCollection>b__6_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9 = comparison4

		INSN_184B71CBA:

		list4.Sort(comparison4) //(Comparison`1 comparison)
		System.Int32 _size3 = list4._size

		if (local32 >= _size3)
            goto INSN_184B71E15
        endif
		ulong local62 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = list4._items
		T t3 = _items3[local32]
		T t4 = _items3[local32]
		T local66 = _items3[72]
		T local67 = _items3[82]

		ProjectM.Compatibility.PersistenceCompatibilityData.SerializeEntityArchetype()
		T local69 = _items3[72]
		local32 += 2
		local32 += local32

		ProjectM.Compatibility.PersistenceCompatibilityData.SerializeEntityArchetype()
		local32 += 1
		endwhile
    
		local32 += 1
		local32 += 40

		INSN_184B71E15:
		return
		throw new System.NullReferenceException()

		INSN_184B71E2E:
		throw new System.NullReferenceException()

		INSN_184B71E3F:

		INSN_184B71E4A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static System.Void SerializeEntityArchetype(System.IO.BinaryWriter writer, ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype persistentEntityArchetype, System.Collections.Generic.Dictionary`2<System.String,System.Int32> componentIdToCompressedIndex)

		writer.Write()
		ulong local3 = 0

		System.Int32 item = componentIdToCompressedIndex.Item

		writer.Write(item) //(Int32 value)
		local3 += 1
		endwhile
    
		//UNKNOWN CLASS OFFSET READ HERE

		writer.Write(item) //(Int32 value)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 item2 = componentIdToCompressedIndex.Item

		writer.Write(item2) //(Int32 value)
		local3 += 1

		if (constant36 == 0)
		endwhile
    
		goto INSN_184B711D4
    

		INSN_184B711D4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static System.Void SerializeWorldData(ProjectM.Compatibility.PersistenceCompatibilityData/WorldData& worldData, System.IO.BinaryWriter writer)
		ulong local2 = 0

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = .Values

		System.Collections.Generic.List`1<ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData> list = System.Linq.Enumerable.ToList<ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData>(values) //(IEnumerable`1 source)
		System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData> <>9__8_0 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9__8_0

		if (<>9__8_0 == 0)
		    ProjectM.Compatibility.PersistenceCompatibilityData/<>c <>c = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9
		    System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData> comparison = new System.Comparison`1<ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData>()

		    comparison..ctor(<>c, {'<SerializeWorldData>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 40
		    ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9 = comparison
		endif
        

		list.Sort(<>9__8_0) //(Comparison`1 comparison)
		System.Int32 _size = list._size

		writer.Write(_size) //(Int32 value)
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 _size2 = list._size

		if (local9 >= _size2)
            goto INSN_184B724E1
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		T t = _items[local11]

		[instruction error - managed method being called is null]

		writer.Write()

		[instruction error - managed method being called is null]

		writer.Write()

		writer.Write(local2) //(Int32 value)

		writer.Write()

		writer.Write()

		writer.Write()

		writer.Write()
		  = .

		writer.Write()
		ulong local18 = 0

		if (local18 >= )
            goto INSN_184B72347
        endif
		ulong local19 = 0
		ulong local20 = 0
		local18 += 32
		t += local18

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		writer.Write()
		local20 += 1

		if (local20 < 4)
		endwhile
        
		goto INSN_184B72524
        
		local19 += 1

		if (local19 >= 4)
            goto INSN_184B72340
        endif

		INSN_184B72340:
		local18 += 1

		INSN_184B72347:

		System.Collections.Generic.List`1<ProjectM.AssetGuid> list2 = System.Linq.Enumerable.ToList<ProjectM.AssetGuid>(local2) //(IEnumerable`1 source)
		System.Comparison`1<ProjectM.AssetGuid> <>9__8_1 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9__8_1

		if (<>9__8_1 != 0)
            goto INSN_184B72402
        endif
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c <>c2 = ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9
		System.Comparison`1<ProjectM.AssetGuid> comparison2 = new System.Comparison`1<ProjectM.AssetGuid>()

		comparison2..ctor(<>c2, {'<SerializeWorldData>b__8_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 48
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c.<>9 = comparison2

		INSN_184B72402:

		list2.Sort(comparison2) //(Comparison`1 comparison)
		System.Int32 _size3 = list2._size

		writer.Write(_size3) //(Int32 value)
		ulong local28 = 0
		System.Int32 32 = 32

		while (local28 < )
		    ulong local29 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    writer.Write(_size3) //(Int32 value)

		    writer.Write(_size3) //(Int32 value)

		    writer.Write()

		    writer.Write()
		    local28 += 1
		     += 16
		endwhile
        
		local10 += 1
		local11 += 48

		INSN_184B724E1:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static ProjectM.Compatibility.PersistenceCompatibilityData DeserializeHeader(System.IO.BinaryReader reader)
		ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData = new ProjectM.Compatibility.PersistenceCompatibilityData()

		persistenceCompatibilityData..ctor()

		System.Int32 int32 = reader.ReadInt32()
		persistenceCompatibilityData.HeaderVersion = int32

		if (int32 == 3)

		    System.Int32 int322 = reader.ReadInt32()
		    persistenceCompatibilityData.ApplicationType = int322

		    ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection gameDataCollection = ProjectM.Compatibility.PersistenceCompatibilityData.DeserializeGameDataCollection()
		    persistenceCompatibilityData.GameData = constant14

		    ProjectM.Compatibility.PersistenceCompatibilityData/WorldData worldData = ProjectM.Compatibility.PersistenceCompatibilityData.DeserializeWorldData(reader) //(BinaryReader reader)
		    persistenceCompatibilityData.World = worldData
		else
		    ulong local11 = 0
		    persistenceCompatibilityData.ApplicationType = 0
		    persistenceCompatibilityData.GameData = local11
		    persistenceCompatibilityData.GameData.RequiredNonPersistentComponents = local11
		    persistenceCompatibilityData.GameData.Prefabs = local11
		    persistenceCompatibilityData.World = local11
		endif
        
		return persistenceCompatibilityData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection DeserializeGameDataCollection(System.IO.BinaryReader reader)
		ulong local1 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.String>()

		dictionary..ctor()

		[instruction error - managed method being called is null]
		ulong local3 = 0

		if (dictionary > 0)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    throw new System.NullReferenceException()
		    local3 += 1
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> dictionary2 = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		dictionary2..ctor()

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if (dictionary2 <= 0)
            goto INSN_184B70726
        endif

		[instruction error - managed method being called is null]

		System.String item = dictionary.Item

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		dictionary2.set_Item()
		local6 += 1

		INSN_184B70726:
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation> dictionary3 = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		dictionary3..ctor()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		if (dictionary3 <= 0)
            goto INSN_184B70823
        endif

		[instruction error - managed method being called is null]

		System.String item2 = dictionary.Item

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		dictionary3.set_Item()
		local12 += 1

		INSN_184B70823:
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation> dictionary4 = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation>()

		dictionary4..ctor()

		[instruction error - managed method being called is null]
		ulong local18 = 0

		if (dictionary4 <= 0)
            goto INSN_184B709C9
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype persistentEntityArchetype = ProjectM.Compatibility.PersistenceCompatibilityData.DeserializeEntityArchetype()

		[instruction error - managed method being called is null]
		System.String[] local21 = persistentEntityArchetype.NonPersistentComponents
		System.String[] local22 = persistentEntityArchetype.NonPersistentComponents
		ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype[] local23 = new ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype[local21]
		ulong local24 = 0

		if (local22 <= 0)
            goto INSN_184B70937
        endif

		ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype persistentEntityArchetype2 = ProjectM.Compatibility.PersistenceCompatibilityData.DeserializeEntityArchetype()
		local24 += 2
		local24 += local23
		local24.m_value = constant59
		local24 += 1

		INSN_184B70937:

		local24.set_Item(dictionary4, dictionary) //(TKey key, TValue value)
		local18 += 1

		INSN_184B709C9:
		persistentEntityArchetype2.NonPersistentComponents = local22
		return persistentEntityArchetype2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype DeserializeEntityArchetype(System.IO.BinaryReader reader, System.Collections.Generic.Dictionary`2<System.Int32,System.String> componentIndexToName)
		ulong local2 = 0

		componentIndexToName.Clear()
		System.String[] local3 = new System.String[0]
		ulong local4 = 0

		if (constant6 > 0)

		    componentIndexToName.Clear()

		    System.String item = il2cppMethodInfo.Item

		    if (item != 0)

		        if (item == 0)
                    goto INSN_184B70437
                endif
		    endif
            
		    local4 += 4
		    il2cppMethodInfo. = item
		    local4 += 1
		endif
        

		componentIndexToName.Clear()
		System.String[] local6 = new System.String[0]

		if (constant18 <= 0)
            goto INSN_184B703DD
        endif

		componentIndexToName.Clear()

		System.String item2 = il2cppMethodInfo.Item

		if (item2 == 0)
            goto INSN_184B703B7
        endif

		if (item2 == 0)
            goto INSN_184B70457
        endif

		INSN_184B703B7:
		local4 += 4
		item2. = item2
		local4 += 1

		INSN_184B703DD:
		reader. = local6
		return reader
		throw new System.NullReferenceException()

		INSN_184B70437:

		INSN_184B70457:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	static ProjectM.Compatibility.PersistenceCompatibilityData/WorldData DeserializeWorldData(System.IO.BinaryReader reader)
		ulong local1 = 0
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.TerrainChunk,ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.TerrainChunk,ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData>()

		dictionary..ctor()

		System.Int32 int32 = reader.ReadInt32()

		if (int32 > 0)

		    System.Int32 int322 = reader.ReadInt32()

		    System.Int32 int323 = reader.ReadInt32()

		    System.Int32 int324 = reader.ReadInt32()

		    System.UInt32 uInt32 = reader.ReadUInt32()

		    System.UInt32 uInt322 = reader.ReadUInt32()

		    System.UInt32 uInt323 = reader.ReadUInt32()

		    System.UInt32 uInt324 = reader.ReadUInt32()

		    System.Int32 int325 = reader.ReadInt32()
		    Unity.Mathematics.float4x4[] local13 = new Unity.Mathematics.float4x4[int325]
		    ulong local14 = 0

		    if (int325 > 0)
		        ulong local15 = 0
		        ulong local16 = 0
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        System.Single single = ProjectM.BinaryReaderExtensions.ReadFloat32(reader) //(BinaryReader reader)

		        [instruction error - managed method being called is null]
		        local17 += 1
		        local16 += 1
		        local14 += 1
		        local14. = single
		        local14. = 
		        local14. = single
		        local14. = 
		    endif
            
		    System.Collections.Generic.HashSet`1<ProjectM.AssetGuid> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.AssetGuid>()

		    hashSet..ctor()

		    System.Int32 int326 = reader.ReadInt32()
		    ulong local24 = 0

		    if (int326 <= 0)
                goto INSN_184B70F2D
            endif

		    System.Int32 int327 = reader.ReadInt32()

		    System.Int32 int328 = reader.ReadInt32()

		    System.Int32 int329 = reader.ReadInt32()

		    System.Int32 int3210 = reader.ReadInt32()

		    System.Boolean boolean = hashSet.Add()
		    local24 += 1

		    INSN_184B70F2D:

		    hashSet.set_Item()
		    int322 += 1
		endif
        
		return dictionary
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	System.String GetName()
		return ""



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)
		System.Int32 headerVersion = previousVersion.HeaderVersion

		if (headerVersion == this.HeaderVersion)
		    ProjectM.ApplicationType applicationType = previousVersion.ApplicationType

		    if (applicationType != this.ApplicationType)
		        ProjectM.ApplicationType applicationType2 = this.ApplicationType

		        System.String string = System.String.Format("The PersistenceCompability versions have mismatching data for 'ApplicationType', so the prefab data is likely not matching due to us stripping in different ways depending on target build. The prefab structures won't match. Old ApplicationType: {0}, Current: {1}!", applicationType, applicationType) //(String format, Object arg0, Object arg1)
		        System.Int32 2 = 2

		        checker.CompatibilityIssue(2, string) //(PersistenceIssueType persistenceIssueType, String issue)
		    endif
            
		    ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection gameData = previousVersion.GameData
		    ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection gameData2 = this.GameData

		    checker.CheckCanLoadFromSave<ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection>(gameData2, gameData) //(T loaderVersion, T saveVersion)
		    ProjectM.Compatibility.PersistenceCompatibilityData/WorldData world = previousVersion.World
		    ProjectM.Compatibility.PersistenceCompatibilityData/WorldData world2 = this.World

		    checker.CheckCanLoadFromSave<ProjectM.Compatibility.PersistenceCompatibilityData/WorldData>(world2, world) //(T loaderVersion, T saveVersion)
		    return
		endif
        
		System.Int32 headerVersion2 = this.HeaderVersion

		System.String string2 = System.String.Format("The PersistenceCompability data had mismatching serialization versions so the data is uncomparable. Old version: {0}, Current: {1}!", headerVersion, headerVersion) //(String format, Object arg0, Object arg1)
		System.Int32 2 = 2

		checker.CompatibilityIssue(2, string2) //(PersistenceIssueType persistenceIssueType, String issue)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData
	System.Void .ctor()

		base..ctor()
		return


