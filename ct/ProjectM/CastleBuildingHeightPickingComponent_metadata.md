Type: ProjectM.CastleBuilding.CastleBuildingHeightPickingComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.ITileSnappable

	Field: HeightOffset
		Type: ProjectM.PlacementHeightOffset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CollisionFilterFlags
		Type: ProjectM.Physics.CollisionFilterFlags
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: OverridePickingPivot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UsePlayerPickingPlane
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PreviewHeightOffset
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: GetConfig:
		Accessibility: Public
		Return Type: ProjectM.HeightPlacementConfig
		File Offset 0x01DFF740
		Ram Offset 0x181e00940
		Virtual Method Slot: 65535

	Method: TryGetTileSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DFF900
		Ram Offset 0x181e00b00
		Virtual Method Slot: 4

		Parameter 0:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 2:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFF950
		Ram Offset 0x181e00b50
		Virtual Method Slot: 65535
