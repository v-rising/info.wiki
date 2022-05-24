Type: ProjectM.CastleBuilding.CastleHeartHelpers:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetConnectedTileModels:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x049AAEF0
		Ram Offset 0x1849abaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castleHeart
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetConnectedCastleFloors:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x049AAE00
		Ram Offset 0x1849aba00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castleHeart
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 2:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 3:
			Name: includeHeart
			Type: System.Boolean
			Default Value: False
	Method: FindAllConnectedFloors:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AAB80
		Ram Offset 0x1849ab780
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
			Name: result
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetConnectedCastleFloorsWithEntityManager:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x049AAD20
		Ram Offset 0x1849ab920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castleHeart
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 3:
			Name: includeHeart
			Type: System.Boolean
			Default Value: False
	Method: FindAllConnectedFloorsWithEntityManager:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AA9F0
		Ram Offset 0x1849ab5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 