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
		File Offset 0x0493B070
		Ram Offset 0x18493bc70
		Virtual Method Slot: 65535

	Method: set_AsInt64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493B630
		Ram Offset 0x18493c230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int64>
			Default Value: 
	Method: get_AsDouble:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Double>
		File Offset 0x0493AFC0
		Ram Offset 0x18493bbc0
		Virtual Method Slot: 65535

	Method: set_AsDouble:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493B560
		Ram Offset 0x18493c160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Double>
			Default Value: 
	Method: get_AsBool:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Boolean>
		File Offset 0x0493AE80
		Ram Offset 0x18493ba80
		Virtual Method Slot: 65535

	Method: set_AsBool:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493B310
		Ram Offset 0x18493bf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
	Method: get_AsUtf8:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0493B270
		Ram Offset 0x18493be70
		Virtual Method Slot: 65535

	Method: set_AsUtf8:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493B7D0
		Ram Offset 0x18493c3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493AA30
		Ram Offset 0x18493b630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.AttributeDataValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493AD60
		Ram Offset 0x18493b960
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493A690
		Ram Offset 0x18493b290
		Virtual Method Slot: 5
