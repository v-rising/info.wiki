Type: ProjectM.HeightPlacementConfig:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: StandardCollisionFilter
		Type: ProjectM.Physics.CollisionFilterFlags
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 129

	Field: HeightOffset
		Type: ProjectM.PlacementHeightOffset
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CollisionFilterFlags
		Type: ProjectM.Physics.CollisionFilterFlags
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OverridePickingPivot
		Type: System.Nullable`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: UsePlayerPickingPlane
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PreviewHeightOffset
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_Default:
		Accessibility: Public
		Return Type: ProjectM.HeightPlacementConfig
		File Offset 0x0189DFC0
		Ram Offset 0x18189ebc0
		Virtual Method Slot: 65535
