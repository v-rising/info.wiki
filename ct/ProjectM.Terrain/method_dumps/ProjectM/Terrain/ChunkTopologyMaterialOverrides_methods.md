Type: ChunkTopologyMaterialOverrides


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkTopologyMaterialOverrides
	static System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material> CreateChunkMaterialRemappingLookup(ProjectM.Terrain.TerrainTileMapData tileMap)
		System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material>()

		dictionary..ctor()
		ProjectM.Terrain.ChunkTopologyMaterialOverrides topologyMaterialOverrides = tileMap.TopologyMaterialOverrides
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(topologyMaterialOverrides, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.ChunkTopologyMaterialOverrides topologyMaterialOverrides2 = tileMap.TopologyMaterialOverrides
		    ProjectM.Terrain.ChunkTopologyMaterialOverrides/MaterialOverride[] materialOverrides = topologyMaterialOverrides2.MaterialOverrides

		    System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<ProjectM.Terrain.ChunkTopologyMaterialOverrides/MaterialOverride>(materialOverrides) //(IEnumerable`1 source)

		    if (isNullOrEmpty == False)
		        ulong local9 = 0
		        System.Int32 length = materialOverrides.Length

		        if (local9 < length)
		            ProjectM.Terrain.ChunkTopologyMaterialOverrides/MaterialOverride materialOverride = materialOverrides[local9]
		            ProjectM.WeakAssetReference`1<UnityEngine.Material> from = materialOverride.From

		            UnityEngine.Material assetInEditor = from.GetAssetInEditor()
		            ProjectM.Terrain.ChunkTopologyMaterialOverrides/MaterialOverride materialOverride2 = materialOverrides[local9]
		            ProjectM.WeakAssetReference`1<UnityEngine.Material> weakAssetReference = materialOverride2.To

		            UnityEngine.Material assetInEditor2 = weakAssetReference.GetAssetInEditor()
		            ulong local18 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Inequality(assetInEditor, local18) //(Object x, Object y)

		            if (boolean2 != False)
		                ulong local21 = 0

		                System.Boolean boolean3 = UnityEngine.Object.op_Inequality(assetInEditor2, local21) //(Object x, Object y)

		                if (boolean3 != False)
		                    throw new System.NullReferenceException()
		                endif
                        
		                local9 += 1
		            endif
                    
		            return dictionary
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkTopologyMaterialOverrides
	static System.Void RemapChunkOverrideMaterials(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity tileEntity, System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material> materialRemappings)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>(tileEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    while (local4 < )

		        System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		        if (boolean2 != False)

		            Unity.Rendering.RenderMesh sharedComponentData = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		            System.Int32 subMesh = sharedComponentData.subMesh

		            System.Boolean boolean3 = materialRemappings.TryGetValue()

		            if (boolean3 != False)

		                .SetSharedComponentData<Unity.Rendering.RenderMesh>()
		            endif
                    
		            local4 += 1
		        endwhile
                
		        throw new System.MissingMethodException()

		        if (local16 != 0)
                    goto INSN_1832D9CA0
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_1832D9CA0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkTopologyMaterialOverrides
	System.Void .ctor()

		base..ctor()
		return


