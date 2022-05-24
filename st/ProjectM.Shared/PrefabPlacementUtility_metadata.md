Type: ProjectM.PrefabPlacementUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetSettingsFor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012001E0
		Ram Offset 0x181200de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 3:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: GetHeightCollisionFlags:
		Accessibility: Public
		Return Type: ProjectM.Physics.CollisionFilterFlags
		File Offset 0x011FFFC0
		Ram Offset 0x181200bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 