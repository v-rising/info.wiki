Type: ProjectM.CollisionDetection:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.CollisionDetection/SortResultByDistance

	Static Field: GRID_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: MAX_RADIUS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Field: EntityMap
		Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.DetectedEntity>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0187ACD0
		Ram Offset 0x18187bed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityMap
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.DetectedEntity>
			Default Value: 
	Method: ToCell:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x02D25790
		Ram Offset 0x182d26990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: OverlappingCircle:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
		File Offset 0x02D256B0
		Ram Offset 0x182d268b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: includeDead
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: ignoreOtherRadius
			Type: System.Boolean
			Default Value: False
	Method: OverlappingCircle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D252F0
		Ram Offset 0x182d264f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: results
			Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
			Default Value: 
		Parameter 3:
			Name: includeDead
			Type: System.Boolean
			Default Value: False
		Parameter 4:
			Name: ignoreOtherRadius
			Type: System.Boolean
			Default Value: False
	Method: OverlappingCircleSortedClosestFirst:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
		File Offset 0x02D25100
		Ram Offset 0x182d26300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: includeDead
			Type: System.Boolean
			Default Value: False
	Method: OverlappingCircleSortedClosestFirst:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D25210
		Ram Offset 0x182d26410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: results
			Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
			Default Value: 
		Parameter 3:
			Name: includeDead
			Type: System.Boolean
			Default Value: False
	Method: IsColliding:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D250A0
		Ram Offset 0x182d262a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: detectedEntity
			Type: ProjectM.DetectedEntity
			Default Value: 
		Parameter 3:
			Name: distanceSqr
			Type: System.Single
			Default Value: 