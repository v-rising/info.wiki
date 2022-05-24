Type: ProjectM.AbilityIgnoreSettingsComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IgnorePostCast
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: IgnoreGlobalCooldown
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: IgnoreAbilityImpair
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E2240
		Ram Offset 0x1822e3440
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
