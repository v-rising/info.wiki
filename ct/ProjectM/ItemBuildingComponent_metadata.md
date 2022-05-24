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
		File Offset 0x02968A50
		Ram Offset 0x182969c50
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
		File Offset 0x00CFF610
		Ram Offset 0x180d00810
		Virtual Method Slot: 4

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
