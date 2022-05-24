Type: ProjectM.ContentTesting.PrefabContentTestAttribute:
	Base Class: 
		System.Attribute

	Interfaces:

	Field: TestName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TestGroupFlags
		Type: ProjectM.ContentTesting.TestGroupFlags
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RunForAbstractPrefabs
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: IsHeavyTest
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FEF80
		Ram Offset 0x1811ffb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: testName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: testGroupFlags
			Type: ProjectM.ContentTesting.TestGroupFlags
			Default Value: 
		Parameter 2:
			Name: runForAbstractPrefabs
			Type: System.Boolean
			Default Value: 