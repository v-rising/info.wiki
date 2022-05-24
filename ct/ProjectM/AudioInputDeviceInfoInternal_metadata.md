Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_DefaultDevice
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_DeviceId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_DeviceName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_DefaultDevice:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022D8AE0
		Ram Offset 0x1822d9ce0
		Virtual Method Slot: 65535

	Method: set_DefaultDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8C30
		Ram Offset 0x1822d9e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DeviceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D8B50
		Ram Offset 0x1822d9d50
		Virtual Method Slot: 65535

	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8CA0
		Ram Offset 0x1822d9ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeviceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D8BC0
		Ram Offset 0x1822d9dc0
		Virtual Method Slot: 65535

	Method: set_DeviceName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8D10
		Ram Offset 0x1822d9f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8920
		Ram Offset 0x1822d9b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8A50
		Ram Offset 0x1822d9c50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D88B0
		Ram Offset 0x1822d9ab0
		Virtual Method Slot: 5
