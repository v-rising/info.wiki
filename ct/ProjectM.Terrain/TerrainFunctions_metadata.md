Type: ProjectM.Terrain.TerrainFunctions:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetBlockWorldPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x02A2C760
		Ram Offset 0x182a2d960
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
		File Offset 0x02A2C7F0
		Ram Offset 0x182a2d9f0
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
		File Offset 0x02A2C890
		Ram Offset 0x182a2da90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshRotationOffset
			Type: System.Int32
			Default Value: 
	Method: BindOngoingModifications:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2C550
		Ram Offset 0x182a2d750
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
		File Offset 0x02A2C6A0
		Ram Offset 0x182a2d8a0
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
		File Offset 0x02A2C9E0
		Ram Offset 0x182a2dbe0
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
		File Offset 0x02A2CB10
		Ram Offset 0x182a2dd10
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
		File Offset 0x02A2CBD0
		Ram Offset 0x182a2ddd0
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
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
