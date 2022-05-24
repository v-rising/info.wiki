Type: Epic.OnlineServices.Lobby.AttributeDataValueInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_AsInt64
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AsDouble
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AsBool
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AsUtf8
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ValueType
		Type: Epic.OnlineServices.AttributeType
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_AsInt64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int64>
		File Offset 0x022D4580
		Ram Offset 0x1822d5780
		Virtual Method Slot: 65535

	Method: set_AsInt64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D4B40
		Ram Offset 0x1822d5d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int64>
			Default Value: 
	Method: get_AsDouble:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Double>
		File Offset 0x022D44D0
		Ram Offset 0x1822d56d0
		Virtual Method Slot: 65535

	Method: set_AsDouble:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D4A70
		Ram Offset 0x1822d5c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Double>
			Default Value: 
	Method: get_AsBool:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Boolean>
		File Offset 0x022D4390
		Ram Offset 0x1822d5590
		Virtual Method Slot: 65535

	Method: set_AsBool:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D4820
		Ram Offset 0x1822d5a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
	Method: get_AsUtf8:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D4780
		Ram Offset 0x1822d5980
		Virtual Method Slot: 65535

	Method: set_AsUtf8:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D4CE0
		Ram Offset 0x1822d5ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D3F40
		Ram Offset 0x1822d5140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.AttributeDataValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D4270
		Ram Offset 0x1822d5470
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D3BA0
		Ram Offset 0x1822d4da0
		Virtual Method Slot: 5
