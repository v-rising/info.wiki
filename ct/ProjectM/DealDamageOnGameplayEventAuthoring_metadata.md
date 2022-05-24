Type: ProjectM.DealDamageOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MainType
		Type: ProjectM.MainDamageType
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MainFactor
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: ResourceFactor
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ResourceModify
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: SiegeFactor
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DamageModifierSettings
		Type: ProjectM.DamageModifierSettings
		Offset in Defining Type: 0x50
		Has Default: False

	Field: IsDoT
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ShowSCT
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: CauseDurabilityLoss
		Type: System.Boolean
		Offset in Defining Type: 0x5A
		Has Default: False

	Field: Ignore_CC
		Type: System.Boolean
		Offset in Defining Type: 0x5B
		Has Default: False

	Field: PrimaryAttack
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: RawDamageValue
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: RawDamagePercent
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE6B80
		Ram Offset 0x182ae7d80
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE6E40
		Ram Offset 0x182ae8040
		Virtual Method Slot: 65535
