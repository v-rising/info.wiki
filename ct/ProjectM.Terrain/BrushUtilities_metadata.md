Type: ProjectM.Terrain.BrushUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetMousePlaneIntersection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D4FA0
		Ram Offset 0x1832d61a0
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
		File Offset 0x032D52B0
		Ram Offset 0x1832d64b0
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
		File Offset 0x032D4DA0
		Ram Offset 0x1832d5fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 
	Method: WorldToGridCoordinate:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainCoordinate
		File Offset 0x032D5170
		Ram Offset 0x1832d6370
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
		File Offset 0x032D4EC0
		Ram Offset 0x1832d60c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
	Method: GridToWorldCoordinate:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x032D4E10
		Ram Offset 0x1832d6010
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
		File Offset 0x032D4D00
		Ram Offset 0x1832d5f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floatCoordinate
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 