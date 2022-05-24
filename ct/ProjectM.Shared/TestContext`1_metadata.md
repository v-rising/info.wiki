Type: ProjectM.ContentTesting.TestContext`1:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Type
		Type: ProjectM.ContentTesting.TestedAssetType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AssetPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RootAssetObject
		Type: T
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsAbstractAsset
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Labels
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F0E8A0
		Ram Offset 0x183f0faa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.ContentTesting.TestedAssetType
			Default Value: 
		Parameter 1:
			Name: assetPath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: assetObject
			Type: T
			Default Value: 
		Parameter 3:
			Name: isAbstractAsset
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: labels
			Type: System.Collections.Generic.HashSet`1<System.String>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F0E800
		Ram Offset 0x183f0fa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: copySettingsFrom
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.Object>
			Default Value: 
		Parameter 1:
			Name: preCastAssetObject
			Type: T
			Default Value: 
	Method: Cast:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestContext`1<Y>
		File Offset 0x02768CF0
		Ram Offset 0x182769ef0
		Virtual Method Slot: 65535
