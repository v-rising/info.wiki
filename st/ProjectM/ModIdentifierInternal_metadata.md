Type: Epic.OnlineServices.Mods.ModIdentifierInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_NamespaceId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ItemId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ArtifactId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Title
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_Version
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_NamespaceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CE82C0
		Ram Offset 0x184ce8ec0
		Virtual Method Slot: 65535

	Method: set_NamespaceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE84F0
		Ram Offset 0x184ce90f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ItemId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CE8250
		Ram Offset 0x184ce8e50
		Virtual Method Slot: 65535

	Method: set_ItemId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE8480
		Ram Offset 0x184ce9080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ArtifactId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CE81E0
		Ram Offset 0x184ce8de0
		Virtual Method Slot: 65535

	Method: set_ArtifactId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE8410
		Ram Offset 0x184ce9010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Title:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CE8330
		Ram Offset 0x184ce8f30
		Virtual Method Slot: 65535

	Method: set_Title:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE8560
		Ram Offset 0x184ce9160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Version:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CE83A0
		Ram Offset 0x184ce8fa0
		Virtual Method Slot: 65535

	Method: set_Version:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE85D0
		Ram Offset 0x184ce91d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE8020
		Ram Offset 0x184ce8c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Mods.ModIdentifier
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE7F90
		Ram Offset 0x184ce8b90
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE7F00
		Ram Offset 0x184ce8b00
		Virtual Method Slot: 5
