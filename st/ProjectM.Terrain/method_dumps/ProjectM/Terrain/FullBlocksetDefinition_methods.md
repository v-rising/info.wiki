Type: FullBlocksetDefinition


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	System.Boolean GetBlockVariants(ProjectM.Terrain.TerrainBlockType blockType, ProjectM.Terrain.FullBlocksetDefinition/BaseBlock& baseBlock)
		ProjectM.Terrain.TileTypeLookup baseTileTypeLookup = this.BaseTileTypeLookup
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex = this.BaseTileTypeLookup.TypeToIndex
		ProjectM.Terrain.TileTypeLookup fullTileTypeLookup = this.FullTileTypeLookup
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex2 = this.FullTileTypeLookup.TypeToIndex

		System.Boolean boolean = ProjectM.Terrain.BlockTypeExtensions.TryGetBaseBlockType()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> baseBlocks = this.BaseBlocks

		    System.Boolean boolean2 = baseBlocks.TryGetValue()
		    return boolean2
		endif
        
		ulong local11 = 0
		baseBlock.BaseBlockType = local11
		baseBlock.Variants = local11
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	System.Boolean TryGetBaseBlock(ProjectM.Terrain.TerrainBaseBlockType baseBlockType, ProjectM.Terrain.FullBlocksetDefinition/BaseBlock& baseBlock)
		System.UInt32 local3 = baseBlockType.value__
		System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> baseBlocks = this.BaseBlocks

		System.Boolean boolean = baseBlocks.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	ProjectM.Terrain.FullBlocksetDefinition/Block GetBlockPrefab(ProjectM.Terrain.BlockTypeId blockTypeId)
		  = blockTypeId.
		ulong local2 = 0
		  = blockTypeId.
		ulong local3 = 0
		  = blockTypeId.
		  = blockTypeId.

		System.Boolean boolean = ProjectM.Terrain.BlockTypeExtensions.TryGetBaseBlockType()

		if (boolean != False)
		      = blockTypeId.

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)
		          = local2.

		        if (local3 < boolean2)
		            ulong local6 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local2.

		            if (local6 != boolean2)
		                local3 += 1
		                local3 += 32
		            endif
                    
		            ulong local7 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local2.
		              = blockTypeId.
		              = blockTypeId.
		            local3 += 1
		              = blockTypeId.
		              = blockTypeId.

		            ProjectM.Terrain.FullBlocksetDefinition/Block block = ProjectM.Terrain.FullBlocksetDefinition/Block.Create()
		        else
		        else
		        endif
                
		    endif
            
		    ProjectM.Terrain.FullBlocksetDefinition/Block empty = ProjectM.Terrain.FullBlocksetDefinition/Block.Empty
		      = .
		    this. = empty
		    this.GridSize = 
		    return this
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	System.Void Dispose()

		if (this.DisposeCollectionsWithBlockset != False)

		    .Dispose()

		    .Dispose()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	static ProjectM.Terrain.FullBlocksetDefinition Create(ProjectM.Terrain.BlockSetData blockSet, Unity.Collections.Allocator allocator)
		ulong local2 = 0
		System.Int32 local3 = allocator.value__
		System.Int32 local4 = allocator.value__

		blockSet..ctor()
		local4 = local3

		..ctor()

		ProjectM.Terrain.FullBlocksetDefinition fullBlocksetDefinition = ProjectM.Terrain.FullBlocksetDefinition.Create()
		return fullBlocksetDefinition
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	static ProjectM.Terrain.FullBlocksetDefinition Create(ProjectM.Terrain.BlockSetData blockSet, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup, System.Boolean disposeCollectionsWithBlockset)
		ulong local4 = 0
		ProjectM.Terrain.FullBlocksetDefinition/<>c__DisplayClass15_0 enumeratorInstance = new ProjectM.Terrain.FullBlocksetDefinition/<>c__DisplayClass15_0()

		enumeratorInstance..ctor()
		enumeratorInstance.blockSet = blockSet
		System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock>()

		dictionary..ctor()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex = fullTileTypeLookup.TypeToIndex

		Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData,ProjectM.Terrain.FullBlocksetDefinition/ResultArchetypeVariant> nativeMultiHashMap = ProjectM.Terrain.FullBlocksetDefinition.BuildBlocksetArchetypes()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex2 = baseTileTypeLookup.TypeToIndex
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex3 = fullTileTypeLookup.TypeToIndex

		ProjectM.Terrain.FullBlocksetDefinition.GenerateBlocks()

		.Dispose()
		System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentTilesByIndex = blockSet.PersistentTilesByIndex
		System.Predicate`1<ProjectM.Terrain.PersistentTileType> predicate = new System.Predicate`1<ProjectM.Terrain.PersistentTileType>()

		predicate..ctor(enumeratorInstance, {'<Create>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Int32 int32 = persistentTilesByIndex.FindIndex(predicate) //(Predicate`1 match)

		if (int32 != -1)
		    ProjectM.Terrain.FullBlocksetDefinition fullBlocksetDefinition = new ProjectM.Terrain.FullBlocksetDefinition()
		    ulong local24 = 0

		    fullBlocksetDefinition..ctor()
		      = fullBlocksetDefinition.
		    fullBlocksetDefinition.GridSize = fullBlocksetDefinition
		    fullBlocksetDefinition.DefaultBlockType = int32
		    fullBlocksetDefinition.DisposeCollectionsWithBlockset = disposeCollectionsWithBlockset
		    fullBlocksetDefinition.BlockSet = local24
		    fullBlocksetDefinition.BaseBlocks = dictionary
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex4 = baseTileTypeLookup.TypeToIndex
		    fullBlocksetDefinition.BaseTileTypeLookup = constant41
		    fullBlocksetDefinition.BaseTileTypeLookup.TypeToIndex = typeToIndex4
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex5 = fullTileTypeLookup.TypeToIndex
		    fullBlocksetDefinition.FullTileTypeLookup = constant45
		    fullBlocksetDefinition.FullTileTypeLookup.TypeToIndex = typeToIndex5
		    return fullBlocksetDefinition
		    throw new System.NullReferenceException()
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("Could not find Default Block Type of BlockSet") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	static Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData,ProjectM.Terrain.FullBlocksetDefinition/ResultArchetypeVariant> BuildBlocksetArchetypes(ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.BlockSetData blockSet)
		ulong local2 = 0
		System.Int32 120 = 120
		ulong local4 = 0
		  = local4.

		..ctor()

		System.Int32 count = .Count

		..ctor()
		ulong local8 = 0
		System.Int32 32 = 32

		if (local8 < count)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    ProjectM.Terrain.FullBlocksetDefinition/Job_PersistantBlockPrefab job_PersistantBlockPrefab = ProjectM.Terrain.FullBlocksetDefinition/Job_PersistantBlockPrefab.Create(local9, local8) //(Int32 persistentPrefabIndex, GameObject gameObject)

		    .Add(local8) //(T& value)
		    local8 += 1
		     += 8
		endif
        

		System.Int32 count2 = local8.Count

		if (local8 >= count2)
            goto INSN_181812725
        endif

		ProjectM.Terrain.BlocksetTileType item = local8.Item

		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileType job_BlocksetTileType = ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileType.Create(local8) //(BlocksetTileType tileType)

		System.Boolean boolean = .Add(item) //(T item)
		local8 += 1

		INSN_181812725:

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BlockGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.BlockGroup> iEnumerable = System.Linq.Enumerable.Cast<ProjectM.Terrain.BlockGroup>(values) //(IEnumerable source)

		ProjectM.Terrain.BlockGroup[] blockGroupArray = System.Linq.Enumerable.ToArray<ProjectM.Terrain.BlockGroup>(iEnumerable) //(IEnumerable`1 source)
		System.Int32 3 = 3

		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel> nativeHashMap = ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype.CalculateValidCornerConfigurations()

		..ctor()

		..ctor()

		Unity.Collections.NativeQueue`1/ParallelWriter<T> parallelWriter = .AsParallelWriter()

		System.Int32 length = .Length
		ulong local35 = 0

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob>()

		.Complete()

		System.Int32 count3 = .Count

		..ctor()

		Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.FullBlocksetDefinition/MergeArchetypeVariationsJob>(local2) //(T jobData)

		.Dispose()

		.Dispose()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()
		fullTileTypeLookup.PersistentTileTypeByIndex = local2
		return fullTileTypeLookup
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	static System.Void GenerateBlocks(ProjectM.Terrain.BlockSetData blockSet, System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> baseBlocks, Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData,ProjectM.Terrain.FullBlocksetDefinition/ResultArchetypeVariant> archetypesWithVariants, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		    ulong local14 = 0

		    .Add()

		    .Add()

		    .Add()

		    .Add()

		    if (local6 < 4)
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex = fullTileTypeLookup.TypeToIndex

		        System.UInt16 item = .Item

		        System.UInt16 item2 = .Item

		        System.UInt16 item3 = .Item

		        System.UInt16 item4 = .Item

		        [instruction error - managed method being called is null]

		        ProjectM.Terrain.TerrainBlockType terrainBlockType = .ToBlockType(item4) //(UInt16 blockTypeCount)
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex2 = fullTileTypeLookup.TypeToIndex

		        System.Boolean boolean2 = ProjectM.Terrain.BlockTypeExtensions.TryGetBaseBlockType()

		        if (boolean2 == False)
                    goto INSN_18181362E
                endif

		        System.Boolean boolean3 = .TryGetValue(local6, local5) //(TKey key, TValue& value)

		        if (boolean3 == False)
		            System.Collections.Generic.List`1<ProjectM.Terrain.FullBlocksetDefinition/BaseBlockVariant> list = new System.Collections.Generic.List`1<ProjectM.Terrain.FullBlocksetDefinition/BaseBlockVariant>()

		            list..ctor()

		            .set_Item(local6, local6) //(TKey key, TValue value)
		        endif
                

		        System.Boolean boolean4 = archetypesWithVariants.TryGetFirstValue()

		        if (boolean4 == False)
                    goto INSN_181813567
                endif
		        System.Collections.Generic.List`1<UnityEngine.GameObject> persistantPrefabLookup = blockSet.PersistantPrefabLookup

		        System.Boolean boolean5 = UnityEngine.Object.op_Equality()

		        if (boolean5 == False)

		            ProjectM.Terrain.TerrainBlock component = boolean4.GetComponent<ProjectM.Terrain.TerrainBlock>()
		            ulong local39 = 0

		            System.Boolean boolean6 = UnityEngine.Object.op_Equality(component, local39) //(Object x, Object y)

		            if (boolean6 == False)
		                local5 += 360
		                local5 += local6
		                 += local5
		                System.UInt64 local42 = (System.UInt64) local5 / 360
		                local42 += local42
		                System.Int64 local43 = local42 * 360
		                local5 -= local43

		                if (component != 0)
		                else
		                endif
                        

		                local5.Add()
		            endif
                    

		            System.Boolean boolean7 = archetypesWithVariants.TryGetNextValue(local5, local5) //(TValue& item, NativeMultiHashMapIterator`1& it)

		            if (boolean7 == False)
		            endwhile
                    
		            goto INSN_181813624
                    
		            local6 += 90
		            local6 += 1
		        endif
                
		    endif
            

		    .Dispose()

		    if (local51 != 0)
                goto INSN_1818136A2
            endif
		    throw new System.MissingMethodException()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181813624:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18181362E:

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("BlockType: ", string) //(String str0, String str1)
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor(string2) //(String message)

		    INSN_1818136A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	static ProjectM.Terrain.TerrainBlockType ArchetypeToBlockType(Unity.Collections.FixedList32`1<System.UInt16> cornerValueToTypeIndex, ProjectM.Terrain.BlockCorners& cornerValueArchetype, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup)

		System.UInt16 item = cornerValueToTypeIndex.Item
		System.UInt16 uInt16 = cornerValueArchetype.C1

		System.UInt16 item2 = cornerValueToTypeIndex.Item
		System.UInt16 uInt162 = cornerValueArchetype.C2

		System.UInt16 item3 = cornerValueToTypeIndex.Item
		System.UInt16 uInt163 = cornerValueArchetype.C3

		System.UInt16 item4 = cornerValueToTypeIndex.Item

		System.UInt16 idCount = fullTileTypeLookup.IdCount

		ProjectM.Terrain.TerrainBlockType terrainBlockType = .ToBlockType(idCount) //(UInt16 blockTypeCount)
		return terrainBlockType



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition
	System.Void .ctor()

		base..ctor()
		return


