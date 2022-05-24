Type: ProjectM.SpawnPrefabOnCastComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Field: SpawnPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Target
		Type: ProjectM.AbilitySpawnTarget
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HoverDistance
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: HoverCondition
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 5

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD7F10
		Ram Offset 0x180bd8b10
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
	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD81B0
		Ram Offset 0x180bd8db0
		Virtual Method Slot: 6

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
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
