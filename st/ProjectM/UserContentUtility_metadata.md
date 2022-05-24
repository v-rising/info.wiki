Type: ProjectM.UserContentUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: HasUnlocked:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A874F0
		Ram Offset 0x184a880f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userContentFlags
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 1:
			Name: requirement
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
	Method: UpdateUserContent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A87500
		Ram Offset 0x184a88100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 