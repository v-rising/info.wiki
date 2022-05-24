Type: ProjectM.CastleBuilding.Placement.PlacementResult:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: HasResult
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PlacementOperation
		Type: ProjectM.CastleBuilding.Placement.PlacementOperation
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UserTeam
		Type: System.Nullable`1<ProjectM.Team>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: KeepTeamDuringTransform
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TileModelsToCreate
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TileModelsToMove
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: TileModelsToBlock
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BlockReasonsPerBlockedTileModel
		Type: Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TileModelsToDestroy
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: TileModelsToAttach
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TileModelsToDetach
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData>
		Offset in Defining Type: 0x90
		Has Default: False

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03876410
		Ram Offset 0x183877610
		Virtual Method Slot: 4
