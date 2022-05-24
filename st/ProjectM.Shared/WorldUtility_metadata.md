Type: ProjectM.WorldUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: FindWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x00793030
		Ram Offset 0x180793c30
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
		File Offset 0x007934F0
		Ram Offset 0x1807940f0
		Virtual Method Slot: 65535

	Method: IsServerWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x007933A0
		Ram Offset 0x180793fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: IsClientWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00793270
		Ram Offset 0x180793e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: IsEditorWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00793350
		Ram Offset 0x180793f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: IsConversionWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00793300
		Ram Offset 0x180793f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: CleanUpPhysicsGarbage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792F70
		Ram Offset 0x180793b70
		Virtual Method Slot: 65535

	Method: SetFixedTimestep:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007933F0
		Ram Offset 0x180793ff0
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