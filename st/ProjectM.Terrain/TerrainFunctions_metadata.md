Type: ProjectM.Terrain.TerrainFunctions:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetBlockWorldPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x0111B2E0
		Ram Offset 0x18111bee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: blockTileSize
			Type: System.UInt32
			Default Value: 
	Method: GetBlockWorldPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x0111B370
		Ram Offset 0x18111bf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: blockTileSize
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: heightOffset
			Type: System.Single
			Default Value: 
	Method: GetBlockWorldRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x0111B410
		Ram Offset 0x18111c010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshRotationOffset
			Type: System.Int32
			Default Value: 
	Method: BindOngoingModifications:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111B0D0
		Ram Offset 0x18111bcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: BindOngoingModifications:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111B220
		Ram Offset 0x18111be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification>
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveOngoingModification:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111B560
		Ram Offset 0x18111c160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveOngoingModification:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111B690
		Ram Offset 0x18111c290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifications
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.OngoingModification>
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetDirty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111B750
		Ram Offset 0x18111c350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: terrain
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
