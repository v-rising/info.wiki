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
		File Offset 0x035C5F80
		Ram Offset 0x1835c7180
		Virtual Method Slot: 65535

	Method: set_NamespaceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C61B0
		Ram Offset 0x1835c73b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ItemId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x035C5F10
		Ram Offset 0x1835c7110
		Virtual Method Slot: 65535

	Method: set_ItemId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C6140
		Ram Offset 0x1835c7340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ArtifactId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x035C5EA0
		Ram Offset 0x1835c70a0
		Virtual Method Slot: 65535

	Method: set_ArtifactId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C60D0
		Ram Offset 0x1835c72d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Title:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x035C5FF0
		Ram Offset 0x1835c71f0
		Virtual Method Slot: 65535

	Method: set_Title:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C6220
		Ram Offset 0x1835c7420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Version:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x035C6060
		Ram Offset 0x1835c7260
		Virtual Method Slot: 65535

	Method: set_Version:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C6290
		Ram Offset 0x1835c7490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C5CE0
		Ram Offset 0x1835c6ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Mods.ModIdentifier
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C5C50
		Ram Offset 0x1835c6e50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C5BC0
		Ram Offset 0x1835c6dc0
		Virtual Method Slot: 5
