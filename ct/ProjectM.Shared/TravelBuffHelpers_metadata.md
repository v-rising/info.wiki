Type: ProjectM.TravelBuffHelpers:
	Base Class: 
		System.Object

	Interfaces:

	Method: FindTravelEndPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x02314EF0
		Ram Offset 0x1823160f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: endPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 4:
			Name: stopAtHighCollision
			Type: System.Boolean
			Default Value: True
		Parameter 5:
			Name: maxHeightDiff
			Type: System.Single
			Default Value: 6
		Parameter 6:
			Name: denyLowerHeight
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: extraDistanceAllowed
			Type: System.Single
			Default Value: 0
		Parameter 8:
			Name: findMaxValidPos
			Type: System.Boolean
			Default Value: False
	Method: TryGetFirstValidPositionBetweenPoints:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023157C0
		Ram Offset 0x1823169c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: endPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 4:
			Name: stepSize
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: maxHeightDiff
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: allowLowerHeight
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: stopAtHighCollision
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: result
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetPositionCollisionFlag:
		Accessibility: Public
		Return Type: ProjectM.Tiles.MapCollisionFlags
		File Offset 0x02315340
		Ram Offset 0x182316540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: maxHeightDiff
			Type: System.Single
			Default Value: 6
		Parameter 4:
			Name: denyLowerHeight
			Type: System.Boolean
			Default Value: False