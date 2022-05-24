Type: ProjectM.Hybrid.HybridEquipmentComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.ContentTesting.IGameObjectContentTest

	Field: Attachments
		Type: ProjectM.HybridEquipmentAttachment[]
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA62B0
		Ram Offset 0x181fa74b0
		Virtual Method Slot: 65535

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 4

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF63D0
		Ram Offset 0x181df75d0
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
