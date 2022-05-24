Type: ProjectM.Tiles.RestrictPlacementAreaAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Static Field: MaximumRadius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RestrictAllTypes
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RestrictSpecificTypes
		Type: ProjectM.Tiles.PlacementTypeDataAsLongs
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RestrictOnlyPlayerBuilding
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RestrictOnlyAgainstEnemies
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C5C20
		Ram Offset 0x1825c6e20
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
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CFF610
		Ram Offset 0x180d00810
		Virtual Method Slot: 7

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C5D30
		Ram Offset 0x1825c6f30
		Virtual Method Slot: 8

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
		File Offset 0x025C5E20
		Ram Offset 0x1825c7020
		Virtual Method Slot: 65535
