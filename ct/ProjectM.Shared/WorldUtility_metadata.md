Type: ProjectM.WorldUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: FindWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x01CFAB10
		Ram Offset 0x181cfbd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: includeInactive
			Type: System.Boolean
			Default Value: True
	Method: get_DefaultWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x01CFAFD0
		Ram Offset 0x181cfc1d0
		Virtual Method Slot: 65535

	Method: IsServerWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CFAE80
		Ram Offset 0x181cfc080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: IsClientWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CFAD50
		Ram Offset 0x181cfbf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: IsEditorWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CFAE30
		Ram Offset 0x181cfc030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: IsConversionWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CFADE0
		Ram Offset 0x181cfbfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: CleanUpPhysicsGarbage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CFAA50
		Ram Offset 0x181cfbc50
		Virtual Method Slot: 65535

	Method: SetFixedTimestep:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CFAED0
		Ram Offset 0x181cfc0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemGroup
			Default Value: 
		Parameter 1:
			Name: enabled
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: deltaTime
			Type: System.Single
			Default Value: 