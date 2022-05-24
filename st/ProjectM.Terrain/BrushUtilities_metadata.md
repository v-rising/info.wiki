Type: ProjectM.Terrain.BrushUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetMousePlaneIntersection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018060D0
		Ram Offset 0x181806cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: mouseInput
			Type: ProjectM.Terrain.EditorMouseInput
			Default Value: 
		Parameter 2:
			Name: intersection
			Type: UnityEngine.Vector3
			Default Value: 
	Method: WorldToGridFloatCoordinate:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x018063E0
		Ram Offset 0x181806fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: brushPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 
	Method: GetGridWorldSize:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01805ED0
		Ram Offset 0x181806ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 
	Method: WorldToGridCoordinate:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainCoordinate
		File Offset 0x018062A0
		Ram Offset 0x181806ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: brushPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 
	Method: GridToWorldCoordinate:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x01805FF0
		Ram Offset 0x181806bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
	Method: GridToWorldCoordinate:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x01805F40
		Ram Offset 0x181806b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gridCoordinate
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 
	Method: ClampToCoord:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainCoordinate
		File Offset 0x01805E30
		Ram Offset 0x181806a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floatCoordinate
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 