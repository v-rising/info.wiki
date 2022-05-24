Type: ProjectM.AiMoveUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryGetTargetPositionFromPath:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022C3EB0
		Ram Offset 0x1822c50b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aiMoveShared
			Type: ProjectM.AiMove_Shared
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: speed
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: FollowPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C3C60
		Ram Offset 0x1822c4e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aiMoveShared
			Type: ProjectM.AiMove_Shared
			Default Value: 
		Parameter 1:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: speed
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 