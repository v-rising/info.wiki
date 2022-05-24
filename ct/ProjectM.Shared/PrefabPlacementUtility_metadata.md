Type: ProjectM.PrefabPlacementUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetSettingsFor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BC9B20
		Ram Offset 0x182bcad20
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
		File Offset 0x02BC9900
		Ram Offset 0x182bcab00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 