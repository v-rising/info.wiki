Type: BaseBlockLookup


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BaseBlockLookup
	System.Void .ctor(System.Int32 capacity, Unity.Collections.Allocator allocator)
		System.Int32 local3 = allocator.value__
		ulong local4 = 0

		..ctor()
		this.BaseBlocks = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BaseBlockLookup
	System.Void Dispose()

		this.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BaseBlockLookup
	System.Boolean TryGetBaseBlock(ProjectM.Terrain.TerrainBaseBlockType baseBlockType, Unity.Entities.Entity& baseBlockEntity)
		System.UInt32 local3 = baseBlockType.value__

		System.Boolean boolean = this.TryGetValue()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BaseBlockLookup
	System.Boolean TryGetBaseBlockVariant(ProjectM.Terrain.BlockTypeId blockTypeId, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BaseBlockVariantBuffer> getBaseBlockVariations, ProjectM.Terrain.BlockPrefabEntity& blockPrefab)
		ulong local6 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex = baseTileTypeLookup.TypeToIndex
		ulong local8 = 0

		System.Boolean boolean = ProjectM.Terrain.BlockTypeExtensions.TryGetBaseBlockType()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetValue()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length != 0)

		            System.Int32 length2 = .Length

		            if (length2 > 0)

		                T item2 = .Item
		                  = .
		                  = .

		                if (local20 == constant27)
                            goto INSN_1832D24FE
                        endif
		                local8 += 1

		                System.Int32 length3 = .Length
		            endif
                    
		            ulong local22 = 0
		            boolean.m_value = local22
		            boolean. = local22
		            boolean. = local22
		            boolean. = local22
		            boolean. = local22
		            boolean. = local22
		            boolean. = local22
		            ulong local23 = 0
		            return local23

		            INSN_1832D24FE:

		            T item3 = local22.Item
		            Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex2 = fullTileTypeLookup.TypeToIndex
		              = .
		              = .

		            ProjectM.Terrain.BlockPrefabEntity blockPrefabEntity = ProjectM.Terrain.BlockPrefabEntity.Create()
		            Unity.Entities.Entity prefabEntity = blockPrefabEntity.PrefabEntity
		              = blockPrefabEntity.
		            blockPrefabEntity.BlockTypeId = constant41
		            blockPrefabEntity.PrefabEntity = prefabEntity
		            blockPrefabEntity. = 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BaseBlockLookup
	System.Boolean TryGetRandomBaseBlockVariant(ProjectM.Terrain.TerrainBlockType blockType, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup, Unity.Mathematics.Random& random, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BaseBlockVariantBuffer> getBaseBlockVariations, ProjectM.Terrain.BlockPrefabEntity& blockVariant)
		ulong local7 = 0
		ulong local9 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex = fullTileTypeLookup.TypeToIndex

		System.Boolean boolean = ProjectM.Terrain.BlockTypeExtensions.TryGetBaseBlockType()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = this.TryGetRandomBaseBlockVariant()

		    if (boolean2 != False)
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> typeToIndex2 = baseTileTypeLookup.TypeToIndex

		        ProjectM.Terrain.BlockPrefabEntity blockPrefabEntity = ProjectM.Terrain.BlockPrefabEntity.Create()
		        Unity.Entities.Entity prefabEntity = blockPrefabEntity.PrefabEntity
		          = blockPrefabEntity.
		        blockPrefabEntity.BlockTypeId = constant12
		        blockPrefabEntity.PrefabEntity = prefabEntity
		        blockPrefabEntity. = 
		    else
		        ulong local20 = 0
		        boolean.m_value = local20
		        boolean. = local20
		        boolean. = local20
		        boolean. = local20
		        boolean. = local20
		        boolean. = local20
		        boolean. = local20
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BaseBlockLookup
	System.Boolean TryGetRandomBaseBlockVariant(ProjectM.Terrain.TerrainBaseBlockType baseBlockType, Unity.Mathematics.Random& random, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BaseBlockVariantBuffer> getBaseBlockVariations, ProjectM.Terrain.BaseBlockVariantBuffer& baseBlockVariant)
		System.UInt32 local5 = baseBlockType.value__
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = this.TryGetValue(local5, local7) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local10 = 0
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		        local7 += 1

		        System.Int32 length2 = .Length

		        if (local10 < local11)
		            random.state = constant24

		            System.Int32 length3 = .Length

		            if (length3 > 0)

		                T item3 = .Item
		                  = .
		                  = .

		                if (length3 != 0)

		                    if (local10 >= local16)
                                goto INSN_1832D29DC
                            endif
		                endif
                        
		                local7 += 1

		                System.Int32 length4 = .Length
		            endif
                    
		        else
		            ulong local20 = 0
		        endif
                
		        return local20


