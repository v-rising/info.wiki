Type: ProjectM.ApplyBuffOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray

	Field: HitEventId
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Buffs
		Type: ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BuffTarget
		Type: ProjectM.ApplyBuffTarget
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SpellTarget
		Type: ProjectM.SetSpellTarget
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: EntityOwner
		Type: ProjectM.SetEntityOwner
		Offset in Defining Type: 0x50
		Has Default: False

	Field: OverrideDuration
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Stacks
		Type: System.Byte
		Offset in Defining Type: 0x5C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CD0F0
		Ram Offset 0x1822ce2f0
		Virtual Method Slot: 9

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
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022CD3D0
		Ram Offset 0x1822ce5d0
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CD530
		Ram Offset 0x1822ce730
		Virtual Method Slot: 65535
