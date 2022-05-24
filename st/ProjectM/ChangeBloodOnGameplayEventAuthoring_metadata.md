Type: ProjectM.ChangeBloodOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BloodValue
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BloodQuality
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: BloodType
		Type: ProjectM.UI.UnitBloodType
		Offset in Defining Type: 0x40
		Has Default: False

	Field: GainBloodType
		Type: ProjectM.GainBloodType
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AF0D0
		Ram Offset 0x1849afcd0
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
	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AF2A0
		Ram Offset 0x1849afea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 10

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 11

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
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
