Type: MergePlacementDataJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.GetPlacementInAreaWork/MergePlacementDataJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 160
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 8 = 8

		.LogIfUnreasonable(8, local7) //(BoundsCheckSource source, Int32 guidHash)
		ulong local8 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> local9 = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		if (local9 > 0)
		    System.Void* local10 = local9.m_Buffer
		    ulong local11 = 0

		    System.Boolean local12 = this.TryGetCoreChunk()

		    if (local12 != False)
		        ulong local13 = 0

		        System.Boolean local15 = this.TryGetChunk()
		        ulong local16 = 0

		        [instruction error - managed method being called is null]

		        T local17 = this.Item
		        ulong local18 = 0
		          = .
		          = .
		          = .
		        ulong local19 = 0

		        ProjectM.TilePosition local20 = ProjectM.TilePosition.GetTilePosition()
		        ProjectM.Tiles.TileRotation local21 = local20.TileRotation
		        ProjectM.Terrain.TerrainChunkLookup local22 = this.TerrainChunks
		        this -= constant22
		        ProjectM.Terrain.TerrainChunkLookup local23 = this.TerrainChunks
		        this -= constant22
		        ulong local24 = 0
		        ulong local25 = 0

		        ProjectM.Tiles.TileRotation local26 = ProjectM.Tiles.TileUtility.SubtractTileRotation(local25, local21) //(TileRotation sourceTileRotation, TileRotation tileRotationToSubtract)
		        ulong local27 = 0

		        ProjectM.BoundsMinMax local28 = local25.Rotate(local21) //(TileRotation tileRotation)

		        this.WriteStaticEntitiesInTerrainChunk()

		        this.WriteStaticEntitiesInTerrainChunk()
		    endif
            
		     += 24

		    if (local12 == False)
		    endif
            

		    if ( <= local2)
                goto INSN_1846790D7
            endif
		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> local29 = this.Entities

		    ProjectM.TileData local30 = .Item

		    ProjectM.TileBlob local31 = .Value

		    ProjectM.TileBlob local32 = .Value

		    T local34 = .Item
		    ulong local35 = 0
		      = .

		    if ( <= local35)
                goto INSN_1846790B0
            endif

		    System.Boolean local37 = local33.Item

		    if (constant34 == 0)
                goto INSN_184679098
            endif

		    ProjectM.PlacementData local38 = .Item
		      = local38.
		    local31.PlacementTiles = constant39
		    ProjectM.Tiles.PlacementTypeData local39 = local38.Requirements
		    local31.PlacementTiles = 
		    ProjectM.Tiles.PlacementTypeFloorFlags local40 = local38.Requirements.FloorFlags
		    local31.PlacementTiles = local39
		    ProjectM.Tiles.PlacementTypeData local41 = local38.Restrictions
		    local31.PlacementTiles = local40
		    ProjectM.Tiles.PlacementTypeFloorFlags local42 = local38.Restrictions.FloorFlags
		    local31.PlacementTiles = local41
		    ProjectM.Tiles.PlacementTypeData local43 = local38.Replaces
		    local31.PlacementTiles = local42
		    ProjectM.Tiles.PlacementTypeFloorFlags local44 = local38.Replaces.FloorFlags
		    local31.PlacementTiles = local43
		    ProjectM.Tiles.PlacementTypeData local45 = local38.AttachesTo
		    local31.PlacementTiles = local44
		    ProjectM.Tiles.PlacementTypeFloorFlags local46 = local38.AttachesTo.FloorFlags
		    local31.PlacementTiles = local45
		    local31.PlacementTiles = local46

		    ProjectM.TileBlob local47 = .Value
		    ulong local48 = 0

		    Unity.Mathematics.int2 local49 = .GetWorldTileFromLocalIndex(local35) //(Int32 localIndex)
		    ulong local50 = 0

		    if (this.IsPrefabEntity != local50)
                goto INSN_184678D77
            endif

		    Unity.Mathematics.int2 local51 = ProjectM.Tiles.TileUtility.RotateTilePosition()

		    INSN_184678D77:
		    ProjectM.Tiles.TileRotation local52 = this.PrefabTileRotation

		    ProjectM.Tiles.TileRotation local53 = ProjectM.Tiles.TileUtility.AddTileRotation()

		    ProjectM.TileBlob local54 = .Value
		    System.Single local56 = local54.PivotSettings.CustomPivotPoint.y

		    ProjectM.Tiles.TileUtility.RotateTilePosition()
		    Unity.Mathematics.int2 local57 = this.PrefabTileOffset
		    local57 += local54
		    ulong local58 = 0
		    local1 += local56
		    local1 += local56

		    System.Boolean local59 = .Contains()

		    if (local59 == False)
                goto INSN_184679093
            endif
		    ulong local60 = 0

		    System.Int32 local61 = .GetLocalIndexFromWorldTile()

		    if (local61 >= )
                goto INSN_184679093
            endif
		    Unity.Collections.NativeArray`1<ProjectM.PlacementData> local62 = this.MergedPlacementArray
		    ulong local63 = 0
		    local62 += constant13
		    local61.m_value = constant44



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.GetPlacementInAreaWork/MergePlacementDataJob
	System.Void WriteStaticEntitiesInTerrainChunk(Unity.Entities.Entity chunkEntity, ProjectM.BoundsMinMax changeBoundsInWorldSpace, ProjectM.BoundsMinMax changeBoundsInChunkSpace, ProjectM.TilePosition terrainChunkTile, Unity.Mathematics.int2 chunkTileOffset)
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 160
		ulong local9 = 0
		ulong local10 = 0

		[instruction error - managed method being called is null]

		if (local6 == 0)

		    System.Boolean local11 = .HasComponent(chunkEntity) //(Entity entity)

		    if (local11 != False)

		        Unity.Entities.DynamicBuffer`1<T> local12 = .Item

		        Unity.Entities.DynamicBuffer`1<T> local14 = .Item

		        T local15 = .Item
		        ulong local16 = 0

		        System.Int32 local17 = .Length

		        if (local17 > 0)

		            T local18 = .Item
		            ulong local19 = 0

		            ProjectM.BoundsMinMax local20 = ProjectM.BoundsMinMax.Intersection()
		            ulong local21 = 0

		            System.Boolean local22 = .IsEmpty()

		            if (local22 == False)
		                ulong local23 = 0
		                ulong local24 = 0

		                ProjectM.Tiles.TileRotation local26 = ProjectM.Tiles.TileUtility.AddTileRotation()
		                ulong local27 = 0

		                ProjectM.BoundsMinMax local28 = local24.Rotate()
		                local24 += constant36
		                 += local28
		                local24 += local6
		                local6 += local24

		                T local31 = local24.Item
		                ulong local32 = 0

		                ProjectM.Tiles.TileRotation local34 = ProjectM.Tiles.TileUtility.AddTileRotation()
		                ulong local35 = 0

		                Unity.Mathematics.int2 local36 = ProjectM.Tiles.TileUtility.RotateTilePosition(local6, local24) //(int2 tile, TileRotation tileRotation)
		                local6 += local36

		                ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData> local37 = .Value

		                ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData> local38 = .Value
		                ulong local39 = 0

		                if ( > local39)

		                    System.Boolean local40 = .Item

		                    if (constant46 != 0)

		                        ProjectM.PlacementData local41 = local37.Item
		                          = local41.
		                        local37.TileDatas = constant50
		                        ProjectM.Tiles.PlacementTypeData local42 = local41.Requirements
		                        local37.LocalBounds = constant38
		                        ProjectM.Tiles.PlacementTypeFloorFlags local43 = local41.Requirements.FloorFlags


