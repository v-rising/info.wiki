Type: ProjectM.Presentation.CanFadeOutComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFD7D0
		Ram Offset 0x181dfe9d0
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
	Method: ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 5

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DF63D0
		Ram Offset 0x181df75d0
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
