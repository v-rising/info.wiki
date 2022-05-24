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
		File Offset 0x00520D60
		Ram Offset 0x180521960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityMap
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2, ProjectM.DetectedEntity>
			Default Value: 
	Method: ToCell:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x013C4AF0
		Ram Offset 0x1813c56f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: OverlappingCircle:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
		File Offset 0x013C4A10
		Ram Offset 0x1813c5610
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
		File Offset 0x013C4650
		Ram Offset 0x1813c5250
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
		File Offset 0x013C4460
		Ram Offset 0x1813c5060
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
		File Offset 0x013C4570
		Ram Offset 0x1813c5170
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
		File Offset 0x013C4400
		Ram Offset 0x1813c5000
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