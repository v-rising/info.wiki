Type: ProjectM.SunUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetPos:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x02C24250
		Ram Offset 0x182c25450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relativeTo
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sun
			Type: ProjectM.Sun
			Default Value: 
	Method: RaycastTo:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C246D0
		Ram Offset 0x182c258d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sun
			Type: ProjectM.Sun
			Default Value: 
		Parameter 2:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 3:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: RunRaycastTo:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C24880
		Ram Offset 0x182c25a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sun
			Type: ProjectM.Sun
			Default Value: 
		Parameter 2:
			Name: collisionSystem
			Type: ProjectM.CollisionSystem
			Default Value: 
		Parameter 3:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: GetRay:
		Accessibility: Public
		Return Type: Unity.Physics.RaycastInput
		File Offset 0x02C24580
		Ram Offset 0x182c25780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sun
			Type: ProjectM.Sun
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 