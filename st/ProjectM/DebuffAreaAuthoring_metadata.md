Type: ProjectM.DebuffAreaAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Debuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RemoveDebuffUponExitArea
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BF2F0
		Ram Offset 0x1849bfef0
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
		File Offset 0x02D11B30
		Ram Offset 0x182d12730
		Virtual Method Slot: 65535
