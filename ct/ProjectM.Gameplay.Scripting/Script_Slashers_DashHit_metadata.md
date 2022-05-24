Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Slashers_DashHit/Server

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ImpactDamage
		Type: ProjectM.DealDamageParameters_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ImpactSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025140A0
		Ram Offset 0x1825152a0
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
		File Offset 0x025103F0
		Ram Offset 0x1825115f0
		Virtual Method Slot: 65535
