Type: ProjectM.AimPrediction:
	Base Class: 
		System.Object

	Interfaces:

	Method: FirstOrderIntercept:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x022C4240
		Ram Offset 0x1822c5440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shooterPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: shooterVelocity
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: shotSpeed
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 4:
			Name: targetVelocity
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: FirstOrderInterceptTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x022C4060
		Ram Offset 0x1822c5260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shotSpeed
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: targetRelativePosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: targetRelativeVelocity
			Type: Unity.Mathematics.float2
			Default Value: 