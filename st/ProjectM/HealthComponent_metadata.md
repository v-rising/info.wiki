Type: ProjectM.HealthComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: UnitBaseStatsType
		Type: ProjectM.UnitBaseStatsType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitStatsAssetSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OverrideMaxHealth
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OverrideMaxHealthFactor
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DestroyOnDeath
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DestroyAfterDuration
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: LowHealthFactor
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LowHealthSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DisableDamageSCT
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04874790
		Ram Offset 0x184875390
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
	Method: RunTest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04874C90
		Ram Offset 0x184875890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04874DD0
		Ram Offset 0x1848759d0
		Virtual Method Slot: 65535
