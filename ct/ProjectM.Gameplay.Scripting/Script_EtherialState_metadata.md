Type: ProjectM.Gameplay.Scripting.Script_EtherialState:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_EtherialState/Server

	Field: DamageReductionFactor
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: VulnerabilityTime
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: EtherealBuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VulnerableBuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025108D0
		Ram Offset 0x182511ad0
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
		File Offset 0x025109E0
		Ram Offset 0x182511be0
		Virtual Method Slot: 65535
