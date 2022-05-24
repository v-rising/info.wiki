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
		File Offset 0x0354E820
		Ram Offset 0x18354fa20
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
		File Offset 0x0354F530
		Ram Offset 0x183550730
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
		File Offset 0x03549B10
		Ram Offset 0x18354ad10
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
		File Offset 0x03546CD0
		Ram Offset 0x183547ed0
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
		File Offset 0x03548C90
		Ram Offset 0x183549e90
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
		File Offset 0x03552EC0
		Ram Offset 0x1835540c0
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
		File Offset 0x03550570
		Ram Offset 0x183551770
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
		File Offset 0x0354E6F0
		Ram Offset 0x18354f8f0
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
		File Offset 0x03540890
		Ram Offset 0x183541a90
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
		File Offset 0x035402D0
		Ram Offset 0x1835414d0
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
		File Offset 0x0353FB60
		Ram Offset 0x183540d60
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
		File Offset 0x03540990
		Ram Offset 0x183541b90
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
		File Offset 0x0354D440
		Ram Offset 0x18354e640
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
		File Offset 0x035475A0
		Ram Offset 0x1835487a0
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
		File Offset 0x03552C50
		Ram Offset 0x183553e50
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
		File Offset 0x03552740
		Ram Offset 0x183553940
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
		File Offset 0x03553060
		Ram Offset 0x183554260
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
		File Offset 0x035485C0
		Ram Offset 0x1835497c0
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
		File Offset 0x03552400
		Ram Offset 0x183553600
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
		File Offset 0x0354E2C0
		Ram Offset 0x18354f4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: GetMergedPlacementJobData:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedPlacementJobData
		File Offset 0x0354E0E0
		Ram Offset 0x18354f2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: GetMergedPlacementDatas:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0354D890
		Ram Offset 0x18354ea90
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
		File Offset 0x0354D310
		Ram Offset 0x18354e510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: GetMergedCastleAreasForTileModel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0354CC60
		Ram Offset 0x18354de60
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
		File Offset 0x0354A270
		Ram Offset 0x18354b470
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
		File Offset 0x03542370
		Ram Offset 0x183543570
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
		File Offset 0x0353E6D0
		Ram Offset 0x18353f8d0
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
		File Offset 0x0353E810
		Ram Offset 0x18353fa10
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
		File Offset 0x03546800
		Ram Offset 0x183547a00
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
		File Offset 0x035459B0
		Ram Offset 0x183546bb0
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
		File Offset 0x035454E0
		Ram Offset 0x1835466e0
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
		File Offset 0x03545E20
		Ram Offset 0x183547020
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
		File Offset 0x03546F70
		Ram Offset 0x183548170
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
		File Offset 0x03540DF0
		Ram Offset 0x183541ff0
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
		File Offset 0x035419C0
		Ram Offset 0x183542bc0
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
		File Offset 0x03542150
		Ram Offset 0x183543350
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
		File Offset 0x03541DF0
		Ram Offset 0x183542ff0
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
		File Offset 0x03541150
		Ram Offset 0x183542350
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
		File Offset 0x03552630
		Ram Offset 0x183553830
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
		File Offset 0x03549010
		Ram Offset 0x18354a210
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
		File Offset 0x03550C90
		Ram Offset 0x183551e90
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
		File Offset 0x03550980
		Ram Offset 0x183551b80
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
		File Offset 0x03547340
		Ram Offset 0x183548540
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
		File Offset 0x0353F410
		Ram Offset 0x183540610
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
		File Offset 0x03547270
		Ram Offset 0x183548470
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
		File Offset 0x03547080
		Ram Offset 0x183548280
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
		File Offset 0x03547150
		Ram Offset 0x183548350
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
		File Offset 0x0353E9E0
		Ram Offset 0x18353fbe0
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
		File Offset 0x03543990
		Ram Offset 0x183544b90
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
		File Offset 0x0354E3C0
		Ram Offset 0x18354f5c0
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
		File Offset 0x03552330
		Ram Offset 0x183553530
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
		File Offset 0x03552180
		Ram Offset 0x183553380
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
		File Offset 0x03552060
		Ram Offset 0x183553260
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
		File Offset 0x03551E50
		Ram Offset 0x183553050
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