Type: ProjectM.AbilityCooldownState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CooldownEndTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CurrentCooldown
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Method: GetCurrentCooldown:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FABEB0
		Ram Offset 0x180facab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: SetCooldown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FABF30
		Ram Offset 0x180facb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cooldown
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: serverTime
			Type: System.Double
			Default Value: 