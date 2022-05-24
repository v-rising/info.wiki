Type: ProjectM.AbilityDPSComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DPSWeight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DamageModifierSettings
		Type: ProjectM.DamageModifierSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04944430
		Ram Offset 0x184945030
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
		File Offset 0x00FAB8A0
		Ram Offset 0x180fac4a0
		Virtual Method Slot: 65535
