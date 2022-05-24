Type: Epic.OnlineServices.Ecom.KeyImageInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Type
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Url
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Width
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Height
		Type: System.UInt32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_Type:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049DCAD0
		Ram Offset 0x1849dd6d0
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DCBB0
		Ram Offset 0x1849dd7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Url:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049DCB40
		Ram Offset 0x1849dd740
		Virtual Method Slot: 65535

	Method: set_Url:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DCC20
		Ram Offset 0x1849dd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Width:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_Width:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Height:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535

	Method: set_Height:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011386E0
		Ram Offset 0x1811392e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DC950
		Ram Offset 0x1849dd550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.KeyImageInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DCA40
		Ram Offset 0x1849dd640
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DC8E0
		Ram Offset 0x1849dd4e0
		Virtual Method Slot: 5
