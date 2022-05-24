Type: ProjectM.CastleBuilding.Items.ItemBuildingComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.ContentTesting.IGameObjectContentTest

	Field: BuildingPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD9250
		Ram Offset 0x184ad9e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 4

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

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
