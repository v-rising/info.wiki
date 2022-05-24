Type: ProjectM.HealOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Who
		Type: ProjectM.HealOnGameplayEventWho
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Health
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: HealthPercent
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HealthPerSpellPower
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: showSCT
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TrueHealing
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04874580
		Ram Offset 0x184875180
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
		File Offset 0x048746F0
		Ram Offset 0x1848752f0
		Virtual Method Slot: 65535
