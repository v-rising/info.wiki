Type: ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring/Server
		ProjectM.Gameplay.Scripting.SmurfProjectileAuthoring/Client

	Field: UpdateSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Damage
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0251BE30
		Ram Offset 0x18251d030
		Virtual Method Slot: 7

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
		File Offset 0x0251BF30
		Ram Offset 0x18251d130
		Virtual Method Slot: 65535
