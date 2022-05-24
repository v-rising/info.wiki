Type: ProjectM.CastleBuilding.Placement.GetPlacementResult:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
		ProjectM.CastleBuilding.Placement.GetPlacementResult/DeadOperation
		ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelSource
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults
		ProjectM.CastleBuilding.Placement.GetPlacementResult/DependencyReason
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency
		ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData
		ProjectM.CastleBuilding.Placement.GetPlacementResult/AttachCancelReason
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData

	Method: GetResult:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementResult
		File Offset 0x019A9650
		Ram Offset 0x1819aa250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: LogDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019AA360
		Ram Offset 0x1819aaf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: dependencyTree
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>
			Default Value: 
		Parameter 3:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 4:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
		Parameter 5:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 6:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 7:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
		Parameter 8:
			Name: finalAttachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
		Parameter 9:
			Name: dependencyTreeIterations
			Type: System.Int32
			Default Value: 
		Parameter 10:
			Name: detachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
			Default Value: 
	Method: GetDismantleResult:
		Accessibility: Private
		Return Type: ProjectM.CastleBuilding.Placement.PlacementResult
		File Offset 0x019A4940
		Ram Offset 0x1819a5540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: CheckSiege:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A1B00
		Ram Offset 0x1819a2700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModel
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel
			Default Value: 
		Parameter 2:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
	Method: GetDeadResult:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementResult
		File Offset 0x019A3AC0
		Ram Offset 0x1819a46c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/DeadOperation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: TryGetUserTeam:
		Accessibility: Private
		Return Type: System.Nullable`1<ProjectM.Team>
		File Offset 0x019ADCF0
		Ram Offset 0x1819ae8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetupInternalTileModelsAndDependencies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019AB3A0
		Ram Offset 0x1819abfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 3:
			Name: dependencyTree
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>
			Default Value: 
		Parameter 4:
			Name: isInternalEntityMap
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, System.Int32>
			Default Value: 
	Method: GetOldTranslationAndRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A9520
		Ram Offset 0x1819aa120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: oldTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: oldRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
	Method: AddInternalTileModel:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0199B6C0
		Ram Offset 0x18199c2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 1:
			Name: tileModelPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: existingEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: oldTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: oldRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 5:
			Name: newTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 6:
			Name: newRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 7:
			Name: source
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelSource
			Default Value: 
	Method: AddInternalTileModelNetworkedChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199B100
		Ram Offset 0x18199bd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: dependencyTree
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>
			Default Value: 
		Parameter 3:
			Name: parentPrefabEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: parentInternalIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: parentTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 6:
			Name: parentRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
	Method: AddInternalTileModelAttachedChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199A990
		Ram Offset 0x18199b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: dependencyTree
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>
			Default Value: 
		Parameter 3:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: parentInternalIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: oldTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 6:
			Name: oldRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 7:
			Name: newTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 8:
			Name: newRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 9:
			Name: checkedEntities
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
	Method: CalculateInternalTileModelBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199B7C0
		Ram Offset 0x18199c3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
	Method: GetMergedLocalBounds:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x019A8270
		Ram Offset 0x1819a8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: prefabEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: FetchAllPlacementDatas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A23D0
		Ram Offset 0x1819a2fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: isInternalEntityMap
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, System.Int32>
			Default Value: 
		Parameter 3:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 4:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
		Parameter 5:
			Name: attachedExternalEntitiesInNewBoundsByInternalIndex
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
		Parameter 6:
			Name: attachedExternalEntitiesInOldBoundsByInternalIndex
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: TryGetStaticPlacementData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019ADA80
		Ram Offset 0x1819ae680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 2:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
	Method: TryGetStaticPlacementDataFromChunk:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019AD570
		Ram Offset 0x1819ae170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 2:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
		Parameter 3:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 4:
			Name: intersectedChunkBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 5:
			Name: chunkTileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 6:
			Name: sceneType
			Type: ProjectM.Terrain.ChunkSceneType
			Default Value: 
	Method: WritePlacement:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019ADE90
		Ram Offset 0x1819aea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 2:
			Name: placementTiles
			Type: ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 4:
			Name: chunkTileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 5:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
	Method: GetCastleAreas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A33F0
		Ram Offset 0x1819a3ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: isInternalEntityMap
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, System.Int32>
			Default Value: 
		Parameter 3:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 4:
			Name: castleAreaPerWorldTile
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData>
			Default Value: 
	Method: TryGetCastleAreasFromChunk:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019AD230
		Ram Offset 0x1819ade30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: intersectedChunkBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: castleAreaPerWorldTile
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData>
			Default Value: 
		Parameter 4:
			Name: sceneType
			Type: ProjectM.Terrain.ChunkSceneType
			Default Value: 
	Method: GetMergedPlacementJobData:
		Accessibility: Private
		Return Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData
		File Offset 0x019A90F0
		Ram Offset 0x1819a9cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: GetMergedPlacementJobData:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData
		File Offset 0x019A8F10
		Ram Offset 0x1819a9b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: GetMergedPlacementDatas:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019A86C0
		Ram Offset 0x1819a92c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData
			Default Value: 
		Parameter 1:
			Name: mergedPlacementDatas
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.PlacementData>
			Default Value: 
		Parameter 2:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: parentTilePosition
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 4:
			Name: parentTileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 5:
			Name: isPrefabEntity
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: checkChildren
			Type: System.Boolean
			Default Value: True
	Method: GetMergedCastleAreasJobData:
		Accessibility: Private
		Return Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData
		File Offset 0x019A8140
		Ram Offset 0x1819a8d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: GetMergedCastleAreasForTileModel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019A7A90
		Ram Offset 0x1819a8690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData
			Default Value: 
		Parameter 1:
			Name: mergedCastleAreaTileDatas
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData>
			Default Value: 
		Parameter 2:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: parentTilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 4:
			Name: isPrefabEntity
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: includeCastleHeartAreas
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: checkChildren
			Type: System.Boolean
			Default Value: True
	Method: GetInternalPlacementResultsAndAttachments:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A50A0
		Ram Offset 0x1819a5ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 3:
			Name: internalTileModelsBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 4:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
		Parameter 5:
			Name: castleAreaPerWorldTile
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData>
			Default Value: 
		Parameter 6:
			Name: dependencyTree
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>
			Default Value: 
		Parameter 7:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 8:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 9:
			Name: newCastleHeartConnections
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
		Parameter 10:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
		Parameter 11:
			Name: finalAttachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
	Method: CheckCastleAreas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199D1A0
		Ram Offset 0x18199dda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: mergedPlacementKeyValuePair
			Type: Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2, ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: castleAreaPerWorldTile
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileCastleAreaData>
			Default Value: 
		Parameter 4:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: castleAreaRequirement
			Type: ProjectM.CastleAreaRequirement
			Default Value: 
		Parameter 6:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 7:
			Name: newCastleHeartConnections
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: inCastleArea
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: AddBlockReason:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01999500
		Ram Offset 0x18199a100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 1:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: blockReason
			Type: ProjectM.CastleBuilding.Placement.BlockReason
			Default Value: 
		Parameter 3:
			Name: avoidDuplicates
			Type: System.Boolean
			Default Value: True
	Method: AddBlockReason:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01999640
		Ram Offset 0x18199a240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 1:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: blockReasonData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData
			Default Value: 
		Parameter 3:
			Name: avoidDuplicates
			Type: System.Boolean
			Default Value: True
	Method: CheckRestrictionAreas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A1630
		Ram Offset 0x1819a2230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: mergedPlacementKeyValuePair
			Type: Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2, ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: worldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 4:
			Name: tilePosition
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 5:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
	Method: CheckMapZoneRestrictions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A07E0
		Ram Offset 0x1819a13e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: mergedPlacementKeyValuePair
			Type: Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2, ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: worldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 4:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
	Method: CheckIfInRestrictionArea:
		Accessibility: Private
		Return Type: ProjectM.CastleBuilding.Placement.BlockReason
		File Offset 0x019A0310
		Ram Offset 0x1819a0f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: characterTeam
			Type: ProjectM.Team
			Default Value: 
		Parameter 2:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 4:
			Name: restrictionAreas
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: tilePosition
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 6:
			Name: placementTypes
			Type: ProjectM.Tiles.PlacementTypeData
			Default Value: 
	Method: CheckPlacementHistory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019A0C50
		Ram Offset 0x1819a1850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: mergedPlacementKeyValuePair
			Type: Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2, ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: worldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 4:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
	Method: ContainsAttachment:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019A1DA0
		Ram Offset 0x1819a29a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
		Parameter 1:
			Name: child
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
			Default Value: 
		Parameter 2:
			Name: parent
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
			Default Value: 
	Method: CancelIfOnlyUpgradeableAndNotUpgrading:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199BC20
		Ram Offset 0x18199c820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 3:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 4:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
	Method: CanclePlacementsBasedOnDependencyTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199C7F0
		Ram Offset 0x18199d3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 1:
			Name: dependencyTree
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelDependency>
			Default Value: 
		Parameter 2:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 3:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 4:
			Name: dependencyTreeIterations
			Type: System.Int32
			Default Value: 
	Method: CancleReplacements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199CF80
		Ram Offset 0x18199db80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 1:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
	Method: CanclePlacementsBasedOnInternalReplacements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199CC20
		Ram Offset 0x18199d820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 1:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 2:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
	Method: CancleAttachments:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199BF80
		Ram Offset 0x18199cb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 3:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
		Parameter 4:
			Name: finalAttachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
	Method: TryGetExistingEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019AD460
		Ram Offset 0x1819ae060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: resultEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetDetachments:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
		File Offset 0x019A3E40
		Ram Offset 0x1819a4a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 2:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 3:
			Name: finalAttachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
		Parameter 4:
			Name: attachedExternalEntitiesInNewBoundsByInternalIndex
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: attachedExternalEntitiesInOldBoundsByInternalIndex
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
		Parameter 6:
			Name: detachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
			Default Value: 
	Method: SetupPlacementResult:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019ABAC0
		Ram Offset 0x1819ac6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: internalTileModels
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel>
			Default Value: 
		Parameter 3:
			Name: internalTileModelBounds
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBounds>
			Default Value: 
		Parameter 4:
			Name: internalTileModelsPlacementResults
			Type: Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelPlacementResults>
			Default Value: 
		Parameter 5:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 6:
			Name: newCastleHeartConnections
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
		Parameter 7:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
		Parameter 8:
			Name: finalAttachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
		Parameter 9:
			Name: detachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
			Default Value: 
		Parameter 10:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: SetupPlacementResultBlockReasons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019AB7B0
		Ram Offset 0x1819ac3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 2:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: internalTileModel
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel
			Default Value: 
	Method: CreateEmtpyResult:
		Accessibility: Private
		Return Type: ProjectM.CastleBuilding.Placement.PlacementResult
		File Offset 0x019A2170
		Ram Offset 0x1819a2d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementOperation
			Type: ProjectM.CastleBuilding.Placement.PlacementOperation
			Default Value: 
		Parameter 1:
			Name: userTeam
			Type: System.Nullable`1<ProjectM.Team>
			Default Value: 
		Parameter 2:
			Name: keepTeamDuringTransform
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: AddDetachmentsBasedOnDestroyDatas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199A240
		Ram Offset 0x18199ae40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: ContainsReplaceData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019A20A0
		Ram Offset 0x1819a2ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: finalReplacements
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalDestroyTileModelData>
			Default Value: 
		Parameter 1:
			Name: entity
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalOrExternalEntityId
			Default Value: 
	Method: ContainsDestroyData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019A1EB0
		Ram Offset 0x1819a2ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelsToDestroy
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData>
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ContainsDetachData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019A1F80
		Ram Offset 0x1819a2b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelsToDetach
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
			Default Value: 
		Parameter 1:
			Name: detachData
			Type: ProjectM.CastleBuilding.Placement.DetachTileModelData
			Default Value: 
	Method: AddDestroyDataRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01999810
		Ram Offset 0x18199a410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementOperation
			Type: ProjectM.CastleBuilding.Placement.PlacementOperation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: checkedEntities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: tileModelsToDestroy
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData>
			Default Value: 
		Parameter 4:
			Name: tileModelsToDetach
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
			Default Value: 
		Parameter 5:
			Name: finalAttachments
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalAttachTileModelData>
			Default Value: 
		Parameter 6:
			Name: currentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: isFromDismantle
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: destroyReason
			Type: ProjectM.CastleBuilding.Placement.TileModelDestroyReason
			Default Value: 
		Parameter 9:
			Name: entityCausedDestruction
			Type: System.Nullable`1<ProjectM.CastleBuilding.Placement.PlacementEntityId>
			Default Value: 
	Method: CheckFloorTerritory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0199E7C0
		Ram Offset 0x18199f3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 2:
			Name: mergedPlacementKeyValuePair
			Type: Unity.Collections.NativeKeyValueArrays`2<Unity.Mathematics.int2, ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: placementDatasPerWorldTile
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.CastleBuilding.Placement.GetPlacementResult/TileModelPlacementData>
			Default Value: 
		Parameter 4:
			Name: userTeam
			Type: System.Nullable`1<ProjectM.Team>
			Default Value: 
		Parameter 5:
			Name: internalTileModel
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel
			Default Value: 
		Parameter 6:
			Name: internalIndex
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: internalTileModelBlockReasons
			Type: Unity.Collections.NativeMultiHashMap`2<System.Int32, ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelBlockReasonData>
			Default Value: 
		Parameter 8:
			Name: newCastleHeartConnections
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: GetNeighbourFloorsAndNearbyCastleFloors:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x019A91F0
		Ram Offset 0x1819a9df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: distanceInFloors
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 3:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 4:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 5:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: TryFindConnectedFloor:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019AD160
		Ram Offset 0x1819add60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorToSearchFrom
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: floorToFind
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: floorEntityToExclude
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
	Method: TryFindConnectedFloorNested:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019ACFB0
		Ram Offset 0x1819adbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: floorToFind
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 3:
			Name: searchedFloors
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: TryFindCastleHeartForFloor:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019ACE90
		Ram Offset 0x1819ada90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: floorEntityToExclude
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 3:
			Name: getCastleHeart
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart>
			Default Value: 
		Parameter 4:
			Name: castleHeart
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindCastleHeartForFloorNested:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x019ACC80
		Ram Offset 0x1819ad880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 2:
			Name: getCastleHeart
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart>
			Default Value: 
		Parameter 3:
			Name: searchedFloors
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: castleHeart
			Type: Unity.Entities.Entity
			Default Value: 