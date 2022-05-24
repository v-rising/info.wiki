Type: ProjectM.UI.NewsData:
	Base Class: 
		System.Object

	Interfaces:

	Field: Ads
		Type: System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: News
		Type: System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Hash
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_Hash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: Process:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E09DE0
		Ram Offset 0x181e0afe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rawData
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
