Type: ProjectM.CastleDecayAndRegenComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DecayPercentageOnTick
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RegenPerecentageOntIck
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DecayThreshold
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CanDieFromDecay
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ChangeModelWhenDecaying
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Field: HealthThreshold
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A7150
		Ram Offset 0x1849a7d50
		Virtual Method Slot: 6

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
		File Offset 0x049A7260
		Ram Offset 0x1849a7e60
		Virtual Method Slot: 65535
